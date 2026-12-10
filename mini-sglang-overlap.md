# mini-sglang 推理之 Overlap 执行机制初探
**概述:** Mini-SGLang 的 Overlap 并非让同一批数据的准备与计算在无依赖前提下并行，而是一种软件流水线：在 GPU 异步执行第 N 批前向的同时，CPU 处理第 N−1 批结果，并尽可能在独立 CUDA stream 上准备第 N+1 批元数据与 H2D。计算流通过 wait_stream 等待本批元数据就绪；结果侧通过 CUDA Event 保证 D2H 完成后再由 CPU 消费。

## 创建cuda stream流
```python
class Scheduler(SchedulerIOMixin):
    def __init__(self, config: SchedulerConfig):
        from minisgl.engine import Engine

        self.engine = Engine(config)

        # use another stream to overlap metadata processing with computation
        self.device = self.engine.device
        self.stream = torch.cuda.Stream(device=self.device) # 准备元数据以及H2D，D2H
        self.engine_stream_ctx = torch.cuda.stream(self.engine.stream) # 计算流，需要的时候切换
        torch.cuda.set_stream(self.stream) #设置为当前流
```

## 服务循环
```python
def run_forever(self) -> NoReturn:
    if ENV.DISABLE_OVERLAP_SCHEDULING:
        with self.engine_stream_ctx:
            self.engine.stream.wait_stream(self.stream)
            while True:
                self.normal_loop() # 做消融实验用的
    else:
        assert torch.cuda.current_stream() == self.stream # 当前必须是stram这个流
        data = None # 上一轮的计算结果，初始为None
        while True:
            data = self.overlap_loop(data) # 返回计算结果
```

## 重叠overlap逻辑
```python
def overlap_loop(self, last_data: ForwardData | None) -> ForwardData | None:
    """
    The main loop of overlapping scheduling and execution.

    It will overlap the execution of current batch and processing of last batch's results,
    which can effectively hide CPU latency and improve GPU utilization.
    """
    blocking = not (
        last_data is not None  # don't block if we have a batch to be processed
        or self.prefill_manager.runnable
        or self.decode_manager.runnable
    )
    for msg in self.receive_msg(blocking=blocking):
        self._process_one_msg(msg)

    forward_input = self._schedule_next_batch()
    ongoing_data = None
    if forward_input is not None:
        with self.engine_stream_ctx:  # run the batch in the engine's stream，切换到计算流
            # Stream 同步，等待调度流完成元数据准备
            self.engine.stream.wait_stream(self.stream)
            ongoing_data = (forward_input, self._forward(forward_input)) # engine_stream_ctx 完成计算推理

    self._process_last_data(last_data) # Event 同步，CPU 计算的是上一轮的结果，
    return ongoing_data # 返回本轮结果
```

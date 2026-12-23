# NVIDIA Jetson 开启 FFmpeg 硬解码
**概述:** 介绍 NVIDIA Jetson 平台基于 jetson-ffmpeg 开启 FFmpeg 硬件解码的实现过程，涵盖补丁集成、源码编译、依赖配置及 h264_nvmpi 解码器使用，并通过 C++ 代码示例演示 H.264 视频流硬件解码。

## 编译安装 jetson-ffmpeg
按照github上的编译流程即可
```bash
git clone https://github.com/Keylost/jetson-ffmpeg.git
cd jetson-ffmpeg
mkdir build
cd build
cmake ..
make
sudo make install
sudo ldconfig
```
## 修补 FFmpeg
由于 FFmpeg 并没有直接集成这个项目提供的 NV-MPI 解码器，需NV-MPI 接口接入 FFmpeg 的编解码体系。按照github上的编译流程即可
```bash
# clone one of supported ffmpeg versions (for example ffmpeg 7.1)
git clone git://source.ffmpeg.org/ffmpeg.git -b release/7.1 --depth=1
# Go to the directory with the jetson-ffmpeg sources and patch the ffmpeg using the ffpatch.sh script.
cd jetson-ffmpeg
./ffpatch.sh ../ffmpeg
# Go to ffmpeg sources directory configure and build ffmpeg with nvmpi enabled and your custom options 
cd ../ffmpeg
./configure --enable-nvmpi --enable-shared --disable-static --prefix=/usr/local
make
sudo make install
```

## 如何在C++中使用 NV-MPI 解码器
### 头文件定义 ffmpeg.h
```cpp
#ifndef _FFMPEG_H_
#define _FFMPEG_H_

#include <cstdint>
#include <string>
#include <thread>

// ffmpeg 头文件，需与打过 nvmpi 补丁并重新编译的 FFmpeg 7.1 对应
extern "C" {
#include <libavcodec/avcodec.h>
#include <libavutil/imgutils.h>
#include <libavutil/time.h>
#include <libavutil/opt.h>
#include <libavutil/pixfmt.h>
#include <libavutil/avutil.h>
#include <libavformat/avformat.h>
#include <libswscale/swscale.h>
};

//回调函数，拉取到完整一帧后做相应的处理，只给伪代码
typedef void (*Callback_func)();

class FFMPEG {
public:
    FFMPEG();
    virtual ~FFMPEG();

    static int32_t Initialization();
    int32_t Release();
    int32_t OpenStream(const char* url, Callback_func callback_func);
    int32_t CaptureData();
    static int32_t AVStreamCallBack(void *param);
protected:
    Callback_func m_CallbackFunc = nullptr;
    std::string m_Url;

    bool m_Running = false;
    bool m_Quit = false;

    std::thread* m_Thread = nullptr;

    int32_t m_VideoStreamIdx = -1;
    AVPacket *m_Packet = nullptr;
    uint8_t *m_RgbData[4] = {nullptr};
    int m_RgbLinesize[4] = {0};

    AVStream *m_VideoStream = nullptr;
    AVCodecContext *m_VideoDecCtx = nullptr;
    const AVCodec* m_VideoDec = nullptr;
    struct SwsContext * m_SCxt = nullptr;
    AVFrame *m_Frame = nullptr;
    AVFormatContext *m_FmtCtx = nullptr;
};

#endif
```
### 源码实现 ffmpeg.cpp
```cpp
#include <fstream>
#include <iostream>

#include "ffmpeg.h"

using namespace std;

FFMPEG::FFMPEG()
{
}

FFMPEG::~FFMPEG()
{
    Release();
    avformat_network_deinit();
}

int32_t FFMPEG::AVStreamCallBack(void* param)
{
    FFMPEG* pFFmpeg = static_cast<FFMPEG*>(param);
    // 返回非 0 会中断阻塞中的 avformat_open_input / av_read_frame
    if (pFFmpeg && pFFmpeg->m_Quit) {
        return 1;
    }
    return 0;
}

int32_t FFMPEG::Initialization()
{
    avformat_network_init();
    return 0;
}

//rtsp格式参考
//rtsp://user:pwd@ip/h264/ch1/main/av_stream
int32_t FFMPEG::OpenStream(const char* url, Callback_func callback_func)
{
    int32_t ret = 0;
    m_Url = url;
    m_CallbackFunc = callback_func;
    m_Quit = false;

    //设置参数，根据具体业务
    AVDictionary* opts = nullptr;
    av_dict_set(&opts, "rtsp_transport", "udp", 0);
    //av_dict_set(&opts, "rtsp_transport", "tcp", 0);
    av_dict_set(&opts, "timeout", "5000000", 0);
    //...

    //上下文信息
    this->m_FmtCtx = avformat_alloc_context();
    this->m_FmtCtx->interrupt_callback.callback = AVStreamCallBack;
    this->m_FmtCtx->interrupt_callback.opaque = this;

    //打开输入
    ret = avformat_open_input(&m_FmtCtx, m_Url.c_str(), nullptr, &opts);
    if (ret < 0) {
        return -1;
    }

    //查找流信息
    ret = avformat_find_stream_info(m_FmtCtx, nullptr);
    if (ret < 0) {
        return -1;
    }

    int index = av_find_best_stream(this->m_FmtCtx, AVMEDIA_TYPE_VIDEO, -1, -1, nullptr, 0);
    if (index < 0) {
        return -1;
    }
    this->m_VideoStreamIdx = index;
    this->m_VideoStream = this->m_FmtCtx->streams[this->m_VideoStreamIdx];

    //按编码类型选择 NV-MPI 硬解码器
    //必须用名称查找，avcodec_find_decoder() 会落到软件解码器
    const char* decoder_name = nullptr;
    switch (this->m_VideoStream->codecpar->codec_id) {
    case AV_CODEC_ID_H264:
        decoder_name = "h264_nvmpi";
        break;
    case AV_CODEC_ID_HEVC:
        decoder_name = "hevc_nvmpi";
        break;
    default:
        return -1;
    }

    av_dump_format(this->m_FmtCtx, 0, m_Url.c_str(), 0);

    m_VideoDec = avcodec_find_decoder_by_name(decoder_name);
    if (nullptr == m_VideoDec) {
        return -1;
    }

    // FFmpeg 5+ 使用独立解码上下文，并从 codecpar 拷贝参数
    this->m_VideoDecCtx = avcodec_alloc_context3(m_VideoDec);
    if (this->m_VideoDecCtx == nullptr) {
        return -1;
    }
    ret = avcodec_parameters_to_context(m_VideoDecCtx, m_VideoStream->codecpar);
    if (ret < 0) {
        return -1;
    }

    //打开硬解码器。h264_nvmpi / hevc_nvmpi 已内置 mp4toannexb，无需手动做 BSF
    ret = avcodec_open2(m_VideoDecCtx, m_VideoDec, nullptr);
    if (ret < 0) {
        return -1;
    }

    this->m_Frame = av_frame_alloc();
    this->m_Packet = av_packet_alloc();
    if (this->m_Frame == nullptr || this->m_Packet == nullptr) {
        return -1;
    }

    // nvmpi 解码输出为系统内存中的 YUV420P
    m_SCxt = sws_getContext(m_VideoDecCtx->width, m_VideoDecCtx->height, AV_PIX_FMT_YUV420P,
        m_VideoDecCtx->width, m_VideoDecCtx->height, AV_PIX_FMT_RGB24, SWS_POINT, nullptr, nullptr, nullptr);
    if (m_SCxt == nullptr) {
        return -1;
    }

    ret = av_image_alloc(m_RgbData, m_RgbLinesize, m_VideoDecCtx->width, m_VideoDecCtx->height, AV_PIX_FMT_RGB24, 1);
    if (ret < 0) {
        return -1;
    }

    //启动线程抓取视频流
    this->m_Running = true;
    m_Thread = new thread(&FFMPEG::CaptureData, this);
    return 0;
}

int32_t FFMPEG::CaptureData()
{
    while (this->m_Running) {
        int32_t ret = av_read_frame(this->m_FmtCtx, this->m_Packet);
        if (ret == AVERROR(EAGAIN)) {
            continue;
        }
        if (ret < 0) {
            break;
        }

        if (this->m_VideoStreamIdx != this->m_Packet->stream_index) {
            av_packet_unref(this->m_Packet);
            continue;
        }

        ret = avcodec_send_packet(m_VideoDecCtx, m_Packet);
        av_packet_unref(this->m_Packet);
        if (ret < 0) {
            continue;
        }

        while (ret >= 0) {
            ret = avcodec_receive_frame(m_VideoDecCtx, m_Frame);
            if (ret == AVERROR(EAGAIN) || ret == AVERROR_EOF) {
                break;
            }
            if (ret < 0) {
                break;
            }

            //解码得到 YUV420P，按需转成 RGB 后回调
            sws_scale(m_SCxt, m_Frame->data, m_Frame->linesize, 0, m_VideoDecCtx->height,
                m_RgbData, m_RgbLinesize);
            if (m_CallbackFunc) {
                m_CallbackFunc();
            }
            av_frame_unref(m_Frame);
        }
    }

    this->m_Running = false;
    return 0;
}

int32_t FFMPEG::Release()
{
    //先置退出标志，打断阻塞读包，再等待拉流线程结束
    m_Quit = true;
    m_Running = false;
    if (m_Thread) {
        if (m_Thread->joinable()) {
            m_Thread->join();
        }
        delete m_Thread;
        m_Thread = nullptr;
    }

    if (m_SCxt) {
        sws_freeContext(m_SCxt);
        m_SCxt = nullptr;
    }
    if (m_RgbData[0]) {
        av_freep(&m_RgbData[0]);
    }
    if (m_Frame) {
        av_frame_free(&m_Frame);
    }
    if (m_Packet) {
        av_packet_free(&m_Packet);
    }
    if (m_VideoDecCtx) {
        avcodec_free_context(&m_VideoDecCtx);
    }
    if (m_FmtCtx) {
        avformat_close_input(&m_FmtCtx);
        m_FmtCtx = nullptr;
    }

    return 0;
}
```

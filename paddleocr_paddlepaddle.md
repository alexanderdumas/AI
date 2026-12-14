# PaddleOCR 基于 Paddle Inference 本地原生高性能 C++ 推理
**概述:** 介绍 PaddleOCR 原生 C++ 推理方案，涵盖 PaddlePaddle 源码编译、PaddleOCR 源码编译、Paddle Inference 推理环境搭建、依赖库配置及模型部署，并通过完整 C++ 代码、OCR 推理与文字结果解析。

## 克隆 PaddleOCR 源码
```bash
git clone https://github.com/PaddlePaddle/PaddleOCR.git
```

## 编译 OpenCV 源码
### 已经克隆了PaddleOCR源码，C++部署推理源码在 PaddleOCR/deploy/cpp_infer 目录，执行命令下载OpenCV源码
```bash
cd deploy/cpp_infer
wget https://paddle-model-ecology.bj.bcebos.com/paddlex/cpp/libs/opencv-4.7.0.tgz
tar -xf opencv-4.7.0.tgz
```
### 配置并编译 OpenCV 库，修改tools/build_opencv.sh脚本
```bash
# root_path="./third_party/opencv-4.7.0"
# 改为绝对路径
root_path="/home/ai-robin/worker/HPC/ocr/PaddleOCR/deploy/cpp_infer/opencv-4.7.0"
install_path=${root_path}/opencv4
build_dir=${root_path}/build

rm -rf ${build_dir}
mkdir ${build_dir}
cd ${build_dir}

cmake .. \
    -DCMAKE_INSTALL_PREFIX=${install_path} \
    -DCMAKE_BUILD_TYPE=Release \
    -DBUILD_SHARED_LIBS=OFF \
    -DWITH_IPP=OFF \
    -DBUILD_IPP_IW=OFF \
    -DWITH_LAPACK=OFF \
    -DWITH_EIGEN=OFF \
    -DCMAKE_INSTALL_LIBDIR=lib64 \
    -DWITH_ZLIB=ON \
    -DBUILD_ZLIB=ON \
    -DWITH_JPEG=ON \
    -DBUILD_JPEG=ON \
    -DWITH_PNG=ON \
    -DBUILD_PNG=ON \
    -DWITH_TIFF=ON \
    -DBUILD_TIFF=ON \
    -DWITH_OPENEXR=ON \
    -DBUILD_OPENEXR=ON \
    -DBUILD_TESTS=OFF \
    -DBUILD_PERF_TESTS=OFF \
    -DBUILD_EXAMPLES=OFF

make -j$(nproc)
make install
```
配置好后执行命令
```bash
bash tools/build_opencv.sh
```

## 编译 Paddle Inference 引擎
### 克隆 Paddle 源码，切换到最新的 releas 分支
```bash
git clone https://github.com/PaddlePaddle/Paddle.git
git checkout release/3.4
```

### 编译 Paddle 源码
```bash
# 创建并进入 build 目录
mkdir build_cuda && cd build_cuda
# 执行 cmake 指令：只使用C++推理，WITH_PYTHON=OFF，无多卡通讯 WITH_NCCL=OFF，开启GPU=ON
make .. -DWITH_PYTHON=OFF \
        -DWITH_TESTING=OFF \
        -DWITH_MKL=ON \
        -DWITH_GPU=ON \
        -DON_INFER=ON \
        -DWITH_NCCL=OFF
make -j$(nproc)
make inference_lib_dist -j$(nproc)
# 编译成功后，所有产出均位于 build_cuda 目录下的 paddle_inference_install_dir 目录内
```

## 编译 PaddleOCR 引擎
编译好了OpenCV和Paddle Inference引擎后，进入到PaddleOCR/deploy/cpp_infer 目录，修改tools/build.sh脚本。
```bash
# openv编译安装目录
OPENCV_DIR=/home/ai-robin/worker/HPC/ocr/PaddleOCR/deploy/cpp_infer/opencv-4.7.0/opencv4
# paddle编译安装目录
LIB_DIR=/home/ai-robin/worker/HPC/ocr/Paddle/build_cuda/paddle_inference_install_dir
# 本机cuda目录
CUDA_LIB_DIR=/usr/local/cuda/lib64
# 本机cudnn目录
CUDNN_LIB_DIR=/usr/lib/x86_64-linux-gnu

BUILD_DIR=build
rm -rf ${BUILD_DIR}
mkdir ${BUILD_DIR}
cd ${BUILD_DIR}

# 开启GPU WITH_GPU=ON，
cmake .. \
    -DPADDLE_LIB=${LIB_DIR} \
    -DWITH_MKL=ON \
    -DWITH_GPU=ON \
    -DWITH_STATIC_LIB=OFF \
    -DWITH_TENSORRT=OFF \
    -DOPENCV_DIR=${OPENCV_DIR} \
    -DCUDNN_LIB=${CUDNN_LIB_DIR} \
    -DCUDA_LIB=${CUDA_LIB_DIR} \
    -DUSE_FREETYPE=OFF

make -j$(nproc)
```

## 编写测试代码
下载识别模型PP-OCRv5_server_rec和检测模型PP-OCRv5_server_det，编写测试C++源码。
```c++
#include "src/api/pipelines/ocr.h"

int main(){
    PaddleOCRParams params;
    // params.doc_orientation_classify_model_dir = "models/PP-LCNet_x1_0_doc_ori_infer"; // 文档方向分类模型路径。
    // params.doc_unwarping_model_dir = "models/UVDoc_infer"; // 文本图像矫正模型路径。
    //params.textline_orientation_model_dir = "models/PP-LCNet_x1_0_textline_ori_infer"; // 文本行方向分类模型路径。
    params.text_detection_model_dir = "/home/ai-robin/Downloads/model/PP-OCRv5_server_det_infer"; // 文本检测模型路径
    params.text_recognition_model_dir = "/home/ai-robin/Downloads/model/PP-OCRv5_server_rec_infer"; // 文本识别模型路径

    params.device = "gpu"; // 推理时使用GPU。请确保编译时添加 -DWITH_GPU=ON 选项，否则使用CPU。
    params.use_doc_orientation_classify = false;  // 不使用文档方向分类模型。
    params.use_doc_unwarping = false; // 不使用文本图像矫正模型。
    params.use_textline_orientation = false; // 不使用文本行方向分类模型。
    params.text_detection_model_name = "PP-OCRv5_server_det"; // 使用 PP-OCRv5_server_det 模型进行检测。
    params.text_recognition_model_name = "PP-OCRv5_server_rec"; // 使用 PP-OCRv5_server_rec 模型进行识别。
    // params.vis_font_dir = "your_vis_font_dir"; // 当编译时添加 -DUSE_FREETYPE=ON 选项，必须提供相应 ttf 字体文件路径。

    auto infer = PaddleOCR(params);
    auto outputs = infer.Predict("/home/ai-robin/Downloads/model/general_ocr_002.png");
    for (auto& output : outputs) {
      output->Print();
      output->SaveToImg("./output/");
      output->SaveToJson("./output/");
    }
}

修改CMakeList.txt,添加如下两行
add_executable(ocr_test cpp_test/main.cpp ${SRC_LIST})
target_link_libraries(ocr_test ${DEPS})
```
编译后执行：./ocr_test，通过nvidia-smi监控GPU占用情况。
至此完整实现PaddleOCR 基于 Paddle Inference 本地原生高性能 C++ 推理过程。

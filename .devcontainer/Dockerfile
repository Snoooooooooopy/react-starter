FROM mcr.microsoft.com/vscode/devcontainers/python:3.10

# 安装依赖项
RUN pip install --upgrade pip && \
    pip install torch==2.4.0 torchvision==0.19.0 torchaudio==2.4.0 \
    numpy==1.26.2 accelerate qwen-vl-utils==0.0.10 flask transformers \
    flash-attn modelscope

# 安装其他依赖
RUN apt-get update && apt-get install -y \
    git \
    libsndfile1

# 安装其他的Python库
RUN pip install qwen-vl-utils[decord]

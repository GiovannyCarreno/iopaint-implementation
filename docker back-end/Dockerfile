FROM nvidia/cuda:11.8.0-runtime-ubuntu20.04

RUN apt-get update && apt-get install -y --no-install-recommends \
    libsm6 libxext6 ffmpeg libfontconfig1 libxrender1 libgl1-mesa-glx \
    curl python3-pip \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN pip3 install --upgrade pip

RUN pip3 install torch==2.1.2 torchvision==0.16.2 \
    --index-url https://download.pytorch.org/whl/cu118

RUN pip3 install iopaint

VOLUME ["/root/.cache"]
EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=10s \
  CMD curl -f http://localhost:8080/ || exit 1

CMD ["iopaint", "start", "--model=lama", "--device=cuda", "--host=0.0.0.0", "--port", "8080"]
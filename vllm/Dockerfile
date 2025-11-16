# 1. Start from the official NVIDIA CUDA base image
# This MUST match the CUDA version your host drivers and PyTorch expect. 12.1.0 is a stable choice.
FROM nvidia/cuda:12.1.0-devel-ubuntu22.04

# 2. Set environment variables to avoid prompts during build
ENV DEBIAN_FRONTEND=noninteractive
ENV TZ=Etc/UTC

# 3. Install Python and other dependencies
RUN apt-get update && \
    apt-get install -y \
    python3.10 \
    python3-pip \
    python3-dev \
    git \
    && rm -rf /var/lib/apt/lists/*

# Make python3 the default python
RUN update-alternatives --install /usr/bin/python python /usr/bin/python3.10 1

# 4. Install vLLM
# This command installs vLLM and its required PyTorch version (with CUDA 12.1)
RUN pip install vllm

# 5. Set the working directory for the container
WORKDIR /app

# The 'command' in docker-compose.yml will override any CMD here
# But we can set a default entrypoint
ENTRYPOINT ["python"]
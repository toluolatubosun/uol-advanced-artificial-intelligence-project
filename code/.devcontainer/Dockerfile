FROM pytorch/pytorch:2.8.0-cuda12.9-cudnn9-runtime

# Install nvidia-utils for nvidia-smi and other basic utilities
RUN apt-get update && apt-get install -y --no-install-recommends \
    nvidia-utils-535 \
    graphviz \
    sudo \
    && rm -rf /var/lib/apt/lists/*
    
# Use conda to manage main env, but install missing packages via pip pinned at the specific versions
RUN pip install --upgrade pip
RUN conda install -y ipykernel notebook \
 && pip install \
    numpy==1.26.4 \
    pandas==2.2.3 \
    matplotlib==3.9.3 \
    seaborn==0.13.2 \
    scikit-learn==1.5.2 \
    bnlearn==0.12.0 \
    pgmpy==0.1.25 \
    gpytorch==1.14 \
    distfit==1.7.3 \
 && conda clean -afy

 # Install Graphviz for DAG visualization
RUN apt-get update && apt-get install -y --no-install-recommends \
    graphviz \
    && rm -rf /var/lib/apt/lists/*
    
# Create non-root user "dev" with home directory
RUN useradd -m -s /bin/bash dev \
    && apt-get update && apt-get install -y --no-install-recommends sudo \
    && rm -rf /var/lib/apt/lists/* \
    && echo "dev ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

# Switch to our dev user
USER dev

CMD ["bash"]
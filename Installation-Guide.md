## Installing Dependencies

### Step 1: Install PyTorch
To install the latest version of PyTorch:
- Follow the official [PyTorch installation guide](https://pytorch.org/get-started/locally/).
- Choose your configuration (e.g., CPU or CUDA) and run the provided `pip` command (e.g., `pip install torch`).

### Step 2: Install CUDA (for GPU Support)
For NVIDIA GPU training, first download and install the CUDA Toolkit:
- Visit the [NVIDIA CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit) page and follow the installation instructions.
- Ensure compatibility with your PyTorch version.

### Step 3: Install Other Dependencies
The project relies on the following Python libraries:
- `torch`: PyTorch framework for deep learning.
- `torch.nn` and `torch.optim`: Neural network and optimization modules from PyTorch.
- `matplotlib`: For plotting training history.
- `transformers`: Hugging Face library for BERT tokenizer and model.
- `scikit-learn`: For label encoding, one-hot encoding, and train-test splitting.
- `pandas`: For handling CSV data.
- `numpy`: For numerical operations and data manipulation.
- `nltk`: For text preprocessing (stopwords).
- `re`: For regular expressions in text preprocessing.
- `random`: For random sampling.
- `torch.utils.data`: For creating data loaders.

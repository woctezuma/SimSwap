
# Preparation

### Installation
**We recommend that you use Anaconda (or venv) with Python 3.12 for installation**
```
conda create -n simswap python=3.12
conda activate simswap
pip install -r requirements.txt
```
- `requirements.txt` pins the dependency versions this branch is tested with (PyTorch 2.16, insightface 2.2, onnxruntime 1.32, numpy 2.5, opencv 5.1, moviepy 2.2). For GPU inference, install the CUDA build of PyTorch matching your CUDA version (see the comment at the top of `requirements.txt`).
- (option): `pip install onnxruntime-gpu` instead of `onnxruntime` to reduce the face-detection inference time (the specific version of onnxruntime-gpu may depend on your machine and CUDA version).
- On headless servers without X libraries, replace `opencv-python` with `opencv-python-headless` (same version).
- We use the face detection and alignment methods from **[insightface](https://github.com/deepinsight/insightface)** for image preprocessing. Download [antelopev2.zip](https://github.com/deepinsight/insightface/releases/download/v0.7/antelopev2.zip) and place the `.onnx` files in `./insightface_func/models/antelope/` — only the detection model `scrfd_10g_bnkps.onnx` is actually used, so extracting just that file is enough. `./download-weights.sh` does this automatically.
- We use the face parsing from **[face-parsing.PyTorch](https://github.com/zllrunning/face-parsing.PyTorch)** for image postprocessing (only needed with `--use_mask`). Please download the relative file and place it in ./parsing_model/checkpoint from [this link](https://drive.google.com/file/d/154JgKpzCPW82qINcVieuPH3fZ2e0P812/view).
- These settings are tested valid on both Windows and Ubuntu.

### Pretrained model
There are two archive files in the drive: **checkpoints.zip** and **arcface_checkpoint.tar**

- **Copy the arcface_checkpoint.tar into ./arcface_model**
- **Unzip checkpoints.zip, place it in the root dir ./**

[[Google Drive]](https://drive.google.com/drive/folders/1jV6_0FIMPC53FZ2HzZNJZGMe55bbu17R?usp=sharing)
[[Baidu Drive]](https://pan.baidu.com/s/1wFV11RVZMHqd-ky4YpLdcA) Password: ```jd2v```

**Simswap 512 (optional)**

The checkpoint of **Simswap 512 beta version** has been uploaded in [Github release](https://github.com/neuralchen/SimSwap/releases/download/512_beta/512.zip).If you want to experience Simswap 512, feel free to try.
- **Unzip 512.zip, place it in the root dir ./checkpoints**.


### Note
We expect users to have GPU with at least 3G memory. For those who do not, we provide [[Colab Notebook implementation]](https://colab.research.google.com/github/neuralchen/SimSwap/blob/main/SimSwap%20colab.ipynb).

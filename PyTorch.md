* [Installing pytorch on WSL2 with Cuda](https://joelognn.medium.com/installing-wsl2-pytorch-and-cuda-on-windows-11-65a739158d76)
 
```
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```
```
>>> import torch
>>> torch.cuda.is_available()
True
>>>
````

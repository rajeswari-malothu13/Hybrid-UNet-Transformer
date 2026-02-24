# HUT-Network
The Hut Transformer is a novel deep learning model designed specifically for the task of image deraining. It employs a transformer-based architecture, which has gained significant attention in various computer vision tasks due to its ability to model long-range dependencies and capture global contextual information. 

## Requirements and Dependencies
Ubuntu 22.04, cuda 11.6 or windows10, cuda 11.6

Python 3.8, Pytorch 1.12.0, torchvision 0.13.1
## Abstract

## Prepare Datasets
Dataset	Rain100H	Rain100L	Rain800	Rain1400 Rain1200 Rain12
Download datasets from the google drive links and place them in this directory. 
[https://pan.baidu.com/share/init?surl=uiTz_ME_9Lq5k0yA6c7ZEw](https://xueyangfu.github.io/projects/cvpr2017.html)

## Training
The training code will be released after the paper is accepted. You should change the path to yours in the Train.py file. Then run the following script to test the trained model

python Train.py

## Testing
You should change the path to yours in the test.py file. Then run the following script to test the trained model:

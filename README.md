# 计算机视觉库的安装

## 实验目的
1. 完成opencv、pytorch以及scikit-learn库的安装
2. 通过代码测试库的功能

## 实验内容
```
import cv2
import torch
import sklearn
import matplotlib.pyplot as plt
```
```
img = cv2.imread("image/test.png")
plt.imshow(img)
```
> <matplotlib.image.AxesImage at 0x23864184810>
>
> ![alt text](image.png)
```
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
print(device)
```
> cuda

## 实验结果分析
成功通过import导入cv2、pytorch以及sklearn库并使用cv2的imread指令读取文件夹下的图片文件，使用matplotlib的imshow显示图片。同时使用了torch.cuda.is_available()检查了cuda是否被启用。

## 实验小结
本次实验顺利完成了opencv、pytorch和scikit-learn库的安装与测试，掌握了常用计算机视觉库的基本使用方法。通过代码验证了库的功能，包括图片读取与显示、CUDA环境检测等，了解了计算机视觉相关库的使用方法以及环境配置方法及其注意事项。
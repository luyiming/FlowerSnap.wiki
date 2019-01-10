# 识花 APP 文档

## 介绍

FlowerSnap APP 使用了 Apple 深度学习框架 CoreML，以及地图与定位框架 MapKit，可以通过拍照或相册选取图片的方式识别花的种类，此外，你还可以分享你的识别结果，在地图中浏览不同地点所拍摄的花卉及其识别结果。

P.S. 最终我没有使用 ARKit，一方面是因为话的 3D 模型是在太少，不好找；另一方面，ARKit 在 FlowerSnap 里的应用也仅限于展示 3D 模型，没有什么大的价值。因此我该用了 MapKit，实现了分享功能。

## 实现

### 主界面
<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/0_main.png" width="300" />
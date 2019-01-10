# 识花 APP 文档

## 介绍

FlowerSnap APP 使用了 Apple 深度学习框架 CoreML，以及地图与定位框架 MapKit，可以通过拍照或相册选取图片的方式识别花的种类，此外，你还可以分享你的识别结果，在地图中浏览不同地点所拍摄的花卉及其识别结果。

P.S. 最终我没有使用 ARKit，一方面是因为话的 3D 模型是在太少，不好找；另一方面，ARKit 在 FlowerSnap 里的应用也仅限于展示 3D 模型，没有什么大的价值。因此我该用了 MapKit，实现了分享功能。

## 实现

### 主界面

<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/0_main.png" width="300" />

主界面很简洁，包含一个 logo，三个 `UIButton` 分别对应三个主要功能。以及右上角的地图分享界面按钮。

这个 logo 是自己设计的，还比较满意。

<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/logo.png" width="200" />

### 拍照/相册

点击`相册`或`拍照`，可以进行图片的选择或拍摄，如下所示：

<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/1_choose_image.png" width="300" />

选择完毕，机器学习模型进行预测，得到结果，我们将概率大于 0.1 的结果展示出来，如下所示。

### ResultViewController

<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/2_result_0.png" width="300" />
<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/2_result_1.png" width="300" />
<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/2_result_2.png" width="300" />

结果展示界面上下由 `SplitViewController` 进行切割，下半部分是一个 `Container View`，通过 `Embed Segue` 嵌入了一个 `PageViewController`，因此所有的预测结果可以通过左右滑动的方式查看。

<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/arc_container.png" width="400" />

#### 百科和图片

点击 `ResultViewController ` 的查看百科、查看图片按钮，将会分别弹出 wiki 百科、必应搜图的界面。

<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/3_web_wiki.png" width="300" />
<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/3_web_bing.png" width="300" />

#### 分享

点击界面右上角的分享按钮，将会弹出分享结果弹窗，如果点击确定，则 APP 会将当前识别结果以及**用户所处的地理位置坐标**传到服务器上，进行保存。之后用户可以在地图界面查看。

<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/4_share.png" width="300" />
<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/4_share_result.png" width="300" />

P.S. 如果在同一未知有多个分享结果，则时间更新的结果会覆盖较旧的结果。

### 地图与分享

在主界面，我们可以通过点击右上角的地图按钮进入地图界面，查看所有用户分享的识别结果。

<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/5_map.png" width="300" />
<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/5_map_callout.png" width="300" />

点击地图上的标价可以弹出详细结果，点击小按钮会弹出结果界面 `ResultViewController`，显示分享的识别结果：

<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/5_map_detail.png" width="300" />

### 历史记录

点击主界面的历史按钮，可以进行历史记录界面。这里记录了我们所有的识别记录，我们可以进行修改与删除。

<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/6_history.png" width="300" />
<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/6_history_edit.png" width="300" />

历史记录通过文件系统保存，不会随 APP 的退出而丢失。

点击历史记录里的任何一个条目，都会弹出相应的识别结果界面。

### 3D-touch

FlowerSnap APP 中加入了 3d-touch 功能，我们可以使用 *Peek and Pop* 查看历史记录，wiki 界面，bing 图片搜索界面等。

<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/7_3dtouch_0.png" width="300" />
<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/7_3dtouch_1.png" width="300" />

我们还可以使用 *Quick Actions* 在 iOS 主屏幕快捷进入拍照或相册选取功能。

<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/7_3dtouch_2.png" width="300" />

## 机器学习模型

模型代码在 [FlowerSnapModel](https://github.com/luyiming/FlowerSnapModel) 仓库。


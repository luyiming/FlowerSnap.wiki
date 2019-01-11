# 识花 APP 文档

## 介绍

FlowerSnap APP 使用了 Apple 深度学习框架 CoreML，以及地图与定位框架 MapKit，可以通过拍照或相册选取图片的方式识别花的种类，此外，你还可以分享你的识别结果，在地图中浏览不同地点所拍摄的花卉及其识别结果。

P.S. 最终我没有使用 ARKit，一方面是因为花的 3D 模型是在太少，不好找；另一方面，ARKit 在 FlowerSnap 里的应用也仅限于展示 3D 模型，没有什么大的价值。因此我改用了 MapKit，实现了识别结果分享的功能。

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

点击界面右上角的分享按钮，将会弹出分享结果弹窗，如果点击确定，则 APP 会将当前识别结果以及用户所处的地理位置坐标**传到服务器上**进行保存。之后用户可以在地图界面查看。

<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/4_share.png" width="300" />
<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/4_share_result.png" width="300" />

P.S. 如果在**同一地点**有多个多个用户的分享结果，则时间上较新的结果会覆盖较旧的结果。

### 地图与分享

在主界面，我们可以通过点击右上角的地图按钮进入地图界面，查看所有用户分享的识别结果。

<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/5_map.png" width="300" />
<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/5_map_callout.png" width="300" />

点击地图上的标价可以弹出详细结果，点击小按钮会弹出结果界面 `ResultViewController`，显示分享的识别结果：

<img src="https://github.com/luyiming/FlowerSnap/blob/master/screenshots/5_map_detail.png" width="300" />

#### 实现细节

当用户点击分享按钮时，后台会通过 `dataTask` 发送 POST 请求，把识别结果发送到服务器上进行保存。

当用户打开地图时，后台会发送 GET 请求，从服务器上取得当前范围内的所有分享结果，然后在地图上展示出来。

当用户点击详情进一步查看识别结果时，后台会再次发送 GET 请求，从服务器上取得详细信息，并展示出来。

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
模型架构为：pretrained DenseNet -> Global Average Pooling -> Logistic Regression

### 结果

模型效果非常好，在两个公开数据集上都取得了不错的结果。

#### flower17 - DenseNet
```
Rank-1: 100.00%
Rank-5: 100.00%

              precision    recall  f1-score   support

 bluebell          1.00      1.00      1.00         4
 buttercup         1.00      1.00      1.00         9
 coltsfoot         1.00      1.00      1.00         8
   cowslip         1.00      1.00      1.00         6
    crocus         1.00      1.00      1.00        10
  daffodil         1.00      1.00      1.00         8
      daisy        1.00      1.00      1.00        12
 dandelion         1.00      1.00      1.00         6
 fritillary        1.00      1.00      1.00         6
      iris         1.00      1.00      1.00        10
lilyvalley         1.00      1.00      1.00        10
     pansy         1.00      1.00      1.00         8
  snowdrop         1.00      1.00      1.00         8
 sunflower         1.00      1.00      1.00        10
tigerlily          1.00      1.00      1.00         9
     tulip         1.00      1.00      1.00         7
windflower         1.00      1.00      1.00         5

 micro avg         1.00      1.00      1.00       136
 macro avg         1.00      1.00      1.00       136
weighted avg       1.00      1.00      1.00       136
```

#### flower102 - DenseNet

```
Rank-1: 95.97%
Rank-5: 99.27%

                           precision    recall  f1-score   support

         alpine sea holly       1.00      1.00      1.00         6
                anthurium       1.00      1.00      1.00        11
                artichoke       1.00      1.00      1.00         7
                   azalea       1.00      0.70      0.82        10
                ball moss       0.83      1.00      0.91         5
           balloon flower       1.00      0.71      0.83         7
           barbeton daisy       1.00      1.00      1.00         6
             bearded iris       1.00      1.00      1.00         5
                 bee balm       1.00      1.00      1.00         9
         bird of paradise       1.00      1.00      1.00         9
       bishop of llandaff       1.00      1.00      1.00        11
         black-eyed susan       1.00      1.00      1.00         4
          blackberry lily       1.00      1.00      1.00         3
           blanket flower       1.00      1.00      1.00         3
         bolero deep blue       1.00      1.00      1.00         3
            bougainvillea       0.73      0.89      0.80         9
                 bromelia       1.00      1.00      1.00         9
                buttercup       1.00      1.00      1.00         3
        californian poppy       1.00      1.00      1.00         8
                 camellia       1.00      0.86      0.92         7
               canna lily       0.67      0.75      0.71         8
         canterbury bells       0.67      0.80      0.73         5
              cape flower       1.00      1.00      1.00        11
                carnation       1.00      0.80      0.89         5
         cautleya spicata       1.00      1.00      1.00        10
                 clematis       0.92      0.92      0.92        12
              colt's foot       1.00      1.00      1.00        13
                columbine       0.90      0.90      0.90        10
         common dandelion       1.00      1.00      1.00         8
               corn poppy       1.00      0.83      0.91         6
                cyclamen        0.95      1.00      0.97        18
                 daffodil       1.00      1.00      1.00         7
              desert-rose       0.80      1.00      0.89         4
         english marigold       1.00      1.00      1.00         5
                fire lily       1.00      1.00      1.00         2
                 foxglove       1.00      0.91      0.95        22
               frangipani       1.00      1.00      1.00        18
               fritillary       1.00      1.00      1.00         9
             garden phlox       0.86      0.86      0.86         7
                    gaura       1.00      1.00      1.00         7
                  gazania       1.00      1.00      1.00         5
                 geranium       1.00      1.00      1.00         6
    giant white arum lily       1.00      1.00      1.00         7
            globe thistle       1.00      1.00      1.00         3
             globe-flower       1.00      1.00      1.00         3
           grape hyacinth       1.00      1.00      1.00         3
         great masterwort       1.00      1.00      1.00         7
hard-leaved pocket orchid       1.00      1.00      1.00         8
                 hibiscus       1.00      1.00      1.00        14
             hippeastrum        1.00      1.00      1.00         5
         japanese anemone       0.86      1.00      0.92         6
              king protea       1.00      1.00      1.00         7
              lenten rose       0.89      1.00      0.94         8
                    lotus       1.00      0.94      0.97        16
         love in the mist       1.00      1.00      1.00         4
                 magnolia       1.00      0.90      0.95        10
                   mallow       0.86      0.86      0.86         7
                 marigold       1.00      1.00      1.00         4
            mexican aster       1.00      1.00      1.00         3
          mexican petunia       1.00      0.90      0.95        10
                monkshood       1.00      1.00      1.00         2
              moon orchid       1.00      0.88      0.93         8
            morning glory       1.00      1.00      1.00        12
            orange dahlia       1.00      1.00      1.00         8
             osteospermum       1.00      1.00      1.00         5
              oxeye daisy       1.00      1.00      1.00         6
           passion flower       1.00      1.00      1.00        16
              pelargonium       1.00      1.00      1.00         6
            peruvian lily       0.86      1.00      0.92        12
                  petunia       0.81      1.00      0.90        26
        pincushion flower       1.00      1.00      1.00         5
            pink primrose       1.00      1.00      1.00         1
      pink-yellow dahlia?       1.00      1.00      1.00         7
               poinsettia       1.00      0.80      0.89         5
                  primula       1.00      0.86      0.92         7
 prince of wales feathers       1.00      1.00      1.00         5
        purple coneflower       1.00      1.00      1.00        11
               red ginger       1.00      1.00      1.00         2
                     rose       1.00      1.00      1.00        15
     ruby-lipped cattleya       1.00      0.86      0.92         7
               siam tulip       1.00      0.50      0.67         2
               silverbush       1.00      1.00      1.00         4
               snapdragon       0.89      0.89      0.89         9
            spear thistle       1.00      1.00      1.00         3
            spring crocus       1.00      1.00      1.00         7
         stemless gentian       1.00      1.00      1.00         8
                sunflower       1.00      1.00      1.00        10
                sweet pea       0.71      1.00      0.83         5
            sweet william       0.86      0.86      0.86         7
               sword lily       0.83      0.91      0.87        11
              thorn apple       1.00      0.94      0.97        16
               tiger lily       1.00      1.00      1.00         6
                toad lily       1.00      1.00      1.00         3
              tree mallow       1.00      1.00      1.00         5
               tree poppy       1.00      1.00      1.00         4
          trumpet creeper       1.00      0.78      0.88         9
               wallflower       1.00      1.00      1.00        24
               water lily       1.00      1.00      1.00        19
               watercress       0.93      0.96      0.95        27
               wild pansy       1.00      1.00      1.00         8
               windflower       1.00      1.00      1.00         6
              yellow iris       1.00      1.00      1.00         2

                micro avg       0.96      0.96      0.96       819
                macro avg       0.97      0.96      0.96       819
             weighted avg       0.96      0.96      0.96       819
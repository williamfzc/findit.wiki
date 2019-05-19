# 定位

该工具主要作为图像识别组件出现，用于在目标图像中寻找模板图片的位置。在当前版本，findit已经能够以本地形态或远程形态出现，适应不同环境的需要，为不同的框架提供图像识别服务。

![feature_matching](https://github.com/williamfzc/findit/blob/master/sample/pics/feature_matching_sample.png)

目前，[stagesep2](https://github.com/williamfzc/stagesep2) 与 [fitch](https://github.com/williamfzc/fitch) 均使用该工具作为图像处理引擎。

# 起因

实际上，早期的findit仅仅是一个非常小的组件，主要用于 [fitch](https://github.com/williamfzc/fitch) 的图像识别模块。通过早期的commit记录可以发现，那个时候这个组件仅有100+行代码，也只支持较简单的模板匹配功能。

完成 fitch 的过程非常累。为了满足我个人的强迫症需求，整个项目采用了彻底的组件化模式，所有的组件都能够独自存在、独立应对各自负责的功能，或被其他项目直接使用。虽然最后完成的结果还算符合预期，但联调的过程非常漫长，工作量不小。除此之外，这个项目也仅仅满足了android端的需要，而ios以及后续更多平台因为一些其他原因，一开始并没有在我的计划内。相比公司级的成熟开源项目（比如airtest吧）的生态，我个人的时间与精力都非常有限，这未免让人感觉有点无力。

非常感谢[这个issue](https://github.com/williamfzc/findit/issues/1)的鼓励，让我重新想起了这个项目。这个时候我才开始发现，实际上这个东西才是图像识别框架的核心，也是最重要的部分。在这之后，我重新对这个项目进行了重构与扩展，为它新增了大量的新特性，让它真正成为了一个独立项目。

https://mp.weixin.qq.com/s?__biz=MzIwMTE1NjQxMQ==&mid=2247600794&idx=1&sn=a37939ade44eb8c225c3404fad14b891&chksm=96f138cea186b1d850c37443ea925ef243fb7cc028d6d044fa4719c3426a521a1be1f07954b3&mpshare=1&scene=1&srcid=0727ciBMPXjTIiSH0XYBUoOX&sharer_sharetime=1658904544267&sharer_shareid=27659cfc69b2d1e23cce8713b78021ba&version=4.0.8.6027&platform=win#rd

引用图像分割（Referring image segmentation）是一项基本的视觉语言任务，旨在从图像中分割出由自然语言表达所引用的对象。这项任务背后的关键挑战之一是利用引用表达来突出图像中的相关位置。解决这个问题的一个范例是利用强大的视觉语言（“跨模态”）解码器来融合从视觉编码器和语言编码器中独立提取的特征。

最近的方法通过利用 Transformer 作为跨模态解码器，在这一范式中取得了显著进步，同时 Transformer 在许多其他视觉语言任务中取得了压倒性的成功。在这项工作中，作者采用不同的方法，通过视觉 Transformer 编码器网络的中间层中语言和视觉特征的早期融合，可以实现明显更好的跨模态对齐。

通过在视觉特征编码阶段进行跨模态特征融合，可以利用 Transformer 编码器的建模能力来挖掘有用的多模态上下文。这样，使用轻量级掩码预测器很容易获得准确的分割结果。本文的方法大大超过了以前在RefCOCO、RefCOCO+ 和 G-Ref 上的最先进方法。

Motivation
给定目标对象的图像和文本描述，参考图像分割（Referring image segmentation）旨在预测描绘该对象的像素级掩码。它为各种应用产生了巨大的价值，例如基于语言的人机交互和图像编辑。与基于固定类别条件的传统单模态视觉分割任务相比，参考图像分割必须处理人类自然语言中更丰富的词汇和句法种类。

在这个任务中，目标对象是从一个自由形式的表达中推断出来的，其中包括表示实体、动作、属性、位置等概念的单词和短语，这些概念按句法规则组织。因此，这项任务的关键挑战是找到与给定文本条件相关的视觉特征。

为了评估所提出方法的有效性，作者对各种主流参考图像分割数据集进行了广泛的实验。本文的 LAVT 在 RefCOCO 、RefCOCO+、G-Ref（UMD partition） 和 G-Ref（Google partition) 进行了实验，将这些数据集的最新技术水平分别提高了 7.08%、6.64%、6.84% 和 8.57%。
# The Language of AI Research

**人工智能研究常用词汇英汉辨析指南**

[huashanjian](https://github.com/huashanjian) · 1.0 版 · 84 页

[下载 PDF](https://github.com/huashanjian/the-language-of-ai-research/releases/download/v1.0/The-Language-of-AI-Research.pdf) · [在线阅读](./The-Language-of-AI-Research.pdf) · [提交勘误](https://github.com/huashanjian/the-language-of-ai-research/issues/new)

同样是 *We suggest that*，为什么第一句译成「我们推测」，第二句却译成「我们建议」？

> We suggest that the model **relies** on color to distinguish bird species.
>
> 我们推测，模型靠颜色区分鸟的种类。

> We suggest that the model **be tested** on grayscale images.
>
> 我们建议用灰度图像测试这个模型。

第一句里，作者提出了一种解释。模型也许是靠颜色认鸟的。第二句里，作者提议把彩色照片换成灰度照片，看看模型还能不能认出这些鸟。

把第一句的 *We* 换成 *The results*，意思又有一点不同。

> **The results suggest** that the model relies on color to distinguish bird species.
>
> 从实验结果看，模型可能靠颜色区分鸟的种类。

这三种用法都收在第 82 页的 *suggest* 条下。

## 书中的几个问题

| 页码 | 问题 |
| --- | --- |
| 5 | 论文里写 *We address this problem*，能译成「我们解决了这个问题」吗？ |
| 20 | 准确率从 40% 提高到 50%，为什么既可以写 *by 10 percentage points*，也可以写 *by 25%*？ |
| 30 | 程序算出了物体的位置。拿它跟手算的结果比，跟实测的位置比，哪一次用 *verify*，哪一次用 *validate*？ |
| 38 | 审稿人说方法 *technically sound*，为什么还会建议退稿？ |
| 46 至 47 | 公司成立于 1998 年，年报误写成 1996 年。摘要写成了 1998 年。它符合事实（*factually correct*），也忠实于原文（*faithful to the source*）吗？ |

## 查词与校稿

- **从中文查英文**　附录 A 从第 58 页开始，按拼音排列 67 组中文词语。比如，查「精度」，可以看到分类准确率、查准率和浮点精度各用哪个词。
- **从英文查用法**　附录 B 从第 64 页开始，收录 218 个词条、305 个义项。每个义项都有英英释义、中文释义、英文例句和译文。有些词头旁标了页码，点击可跳到正文看例子。
- **截稿前自查**　第 52 至 54 页。检查数字的比较对象、结论的适用范围和容易写反的句式。

## 许可

© 2026 huashanjian。本书原创内容及本页文字采用 [MIT + NO CLAUDE 许可协议（MITNC-1.0）](./LICENSE)。

书中引用的文字和图表归原权利人所有。第 25 页图 8 引自 [Radford 等人的论文第 19 页图 17](https://arxiv.org/pdf/2103.00020v1#page=19)，第 28 页图 10 引自 [He 等人的论文第 1 页图 1](https://arxiv.org/pdf/1512.03385v1#page=1)。第三方图文及内嵌字体沿用各自的许可条款。

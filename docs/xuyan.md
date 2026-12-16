# 序言

## 为什么是 "The Hard Way"

你的课题组里，Python 脚本无处不在：解析 OUTCAR 的、批量生成输入的、画能带的、跑收敛测试的。它们都是别人（或 AI）写的，你是**使用者**而不是**作者**。现状可以维持，直到某天：

- 脚本报错，作者已毕业；
- AI 写了个新脚本，逻辑你读不懂，结果你不敢用；
- 你想改一点小功能，改完整个崩了。

姊妹篇 WT 书 Chapter 8 说过"AI 工作流黑箱"怎么打开——那个答案的**前置技能就是本书**。AI 交付的每个 `*.py`，本质上就是本书 Chapter 2-4 的语法 + Chapter 3 的套路。你读不懂它们，不是因为你笨，是因为地基没打。

所以本书的承诺很朴素：**读完你能看懂科研脚本，并独立写出数据分析级别的小工具。** 不承诺更多——深度学习框架、Web 后端那些，不在射程内，也不该是你的下一步。

## 心态：主动行动、思考

老三样，做不到劝退：

1. **别只看不练。** 每段代码自己敲进解释器跑一遍。Python 的学习成本全在"眼会手不会"上。
2. **报错先自己读。** Python 的报错（Traceback）是所有语言里最友善的，最后一行是错误类型，往上找你的文件名和行号。Ch8 急诊室会专门练。
3. **多问为什么。** `import numpy as np` 为什么是惯例？`if __name__ == '__main__'` 为什么长这样？每个"咒语"本书都会拆给你看。

## 关于三本书的衔接

- [QE 书](https://pauli589.github.io/Learn-QE-the-Hard-Way/) 的输出文件（scf.out、band.dat、DOS）是本书 Ch7（文件与绘图）的解剖对象；
- [W90 书](https://pauli589.github.io/Learn-Wannier90-the-Hard-Way/) 的插值能带对比（Ex3.4）是本书 Ex5.1 的综合实战；
- [WT 书](https://pauli589.github.io/Learn-WannierTools-the-Hard-Way/) 的对账脚本（Ex8.4 练习里的 `check_ohc.py`）是本书 Chapter 4 的直接应用。

## 总结

- The Hard Way = 敲代码 + 读 Traceback + 拆咒语；
- 目标：看懂科研脚本 + 独立写数据工具；
- 它是 AI 工作流黑箱的钥匙坯。

## 致谢

- 感谢大师兄 [LVASPTHW](https://lvaspthw.readthedocs.io/en/latest/)；
- 感谢 Zed Shaw 的原版 *Learn Python the Hard Way*（书名与教学哲学的来源）；
- 感谢 Python 科学计算社区（numpy/matplotlib/astropy 等无数基金会和志愿者）。

师兄
2026 年 12 月

# Ex3.3 解析 DFT 输出实战：OUTCAR 与 pw.x

**本节目标：** 综合运用 Chapter 2 全部技能，写两个真实解析器：VASP 的 OUTCAR 能量提取 + QE 的能带数据提取。这是全书"脚本即生产力"的成军时刻。

## 1 通用解析框架（先立骨架）

所有 DFT 输出解析器共用一个骨架：

```python
def extract(pattern, filename, col, cast=float):
    """从文件中提取含 pattern 的行, 返回第 col 列（cast 类型）的列表。"""
    results = []
    with open(filename, encoding="utf-8", errors="ignore") as f:
        for line in f:
            if pattern in line:
                try:
                    results.append(cast(line.split()[col]))
                except (ValueError, IndexError):
                    continue          # 坏行跳过, 不让整个解析崩掉
    return results
```

**这个 10 行函数能解析 80% 的场景**：换 pattern/col 就是新解析器。以后你读 AI 写的解析脚本，会发现它们都长这样（只是更防御）。

## 2 实战 A：OUTCAR 能量与力

OUTCAR 里目标行长这样（先肉眼确认——Ex2.4 的规矩）：

```
  free  energy   TOTEN    =     -15.847234 eV
```

```python
def read_toten(filename):
    """提取 OUTCAR 离子步的 TOTEN (eV)。"""
    return extract("TOTEN", filename, 4)

es = read_toten("OUTCAR")
print(f"{len(es)} ionic steps, final E = {es[-1]:.6f} eV")
```

再进一步：收敛轨迹 + ΔE（弛豫是否收敛的自动判断）：

```python
import numpy as np
es = np.array(read_toten("OUTCAR"))
de = np.abs(np.diff(es)) * 1000            # 相邻离子步能量差 (meV)
for i, d in enumerate(de, 1):
    print(f"step {i}: dE = {d:.3f} meV")
print("relaxed" if de[-1] < 1.0 else "NOT converged")
```

## 3 实战 B：QE 输出的 SCF 能量

pw.x 输出行：`     total energy  =   -15.84723412 Ry`——注意 `=` 前后是空格分隔，第 4 列是数值（Ex2.4 练过）：

```python
es_ry = extract("total energy  =", "scf.out", 4)
```

小心两个坑（真实世界教学）：

1. `total energy` 在输出里出现**两种**（迭代中的和最终的 `!` 开头行）——精确匹配 `"!    total energy"` 或加 `"total energy  ="` 过滤；
2. 最终行前有 `!`，split 后列号会**移位**（多了个 `!` 列）——所以先 print 几行看清楚再定列号。

## 4 实战 C：Wannier90 band.dat → 能带对比数据

```python
import numpy as np

w90 = np.loadtxt("wannier90_band.dat")     # k序号, E, k距离
# 直接就是 numpy 数组——Ex3.1 的 loadtxt + 切列
e_interp = w90[:, 1]
```

（完整对比逻辑 = Ex5.1 综合实战，这里先存好数据。）

## 5 组装：一个可复用的解析工具模块

把上面的函数存成 `dft_io.py`（Ex4.1 教你正式组织），从此你的解析器库开始积累：

```python
# dft_io.py
def read_toten_vasp(fn): ...
def read_energy_qe(fn): ...
def load_band_w90(fn): ...
```

**"自己的工具库"就是这么长出来的**：每次写解析器，顺手放进这个模块，半年后你就有了一座小金矿。

## 6 本节总结

- 十行通用解析框架 = extract(pattern, file, col)；
- 实战三连：OUTCAR TOTEN / pw.x 总能 / W90 band.dat；
- 坑预演：关键词多种出现形式、split 列号移位——先看文件再写规则。

## 师兄提醒

!!! note "解析器的验收习惯"

    写完解析器，**必须用肉眼抽查三个值**：脚本取出的数字 vs 你在原文件里找到的数字。三个对上才算交付。这个习惯 = 姊妹篇 AI 工作流的"列合同审计"的平民版——它防的是"解析成功但取的是错列"这种最阴的错。

## 练习

1. 用 extract 框架写 `read_fermi_energy`（OUTCAR 的 `E-fermi` 行）。
2. 对你项目的真实输出文件跑解析器，肉眼抽查三个值。

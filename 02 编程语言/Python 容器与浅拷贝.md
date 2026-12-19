---
aliases:
  - "第一章"
  - "Python"
  - "深拷贝"
  - "列表切片"
tags:
  - 编程/Python
---

# Python 容器与浅拷贝

`b = a` 给同一个对象增加了一个名字。**重新给名字赋值**和**修改对象本身**，会产生不同的结果。

## 用颜色列表试一次

```python
rgb = ["Red", "Green", "Blue"]
rgba = rgb
print(rgba is rgb)               # True
rgba.append("Alph")
print(rgb)                       # ['Red', 'Green', 'Blue', 'Alph']

correct_rgba = rgba[:]
correct_rgba[-1] = "Alpha"
print(rgba[-1], correct_rgba[-1])  # Alph Alpha
rgba = ["black"]                  # 只改变 rgba 的绑定
print(rgb[-1])                    # Alph
```

`is` 比较对象身份，`==` 比较值。两个刚复制出来的列表可以值相等且身份不同。用 `id` 也能观察同一时刻的对象身份，直接写 `is` 更清楚。

## 嵌套列表为什么还会一起变

| 写法 | 外层列表 | 内部可变对象 | 适合 |
| --- | --- | --- | --- |
| `b = a` | 共用 | 共用 | 有意共享状态 |
| `b = a[:]`、`a.copy()` | 新建 | 仍共用 | 只增删或替换外层元素 |
| `b = deepcopy(a)` | 对普通列表新建 | 递归复制普通子列表 | 需要独立编辑嵌套数据 |

```python
from copy import deepcopy

a = [[1], [2]]
b = a.copy()
c = deepcopy(a)
b[0].append(9)
print(a, b, c)        # [[1, 9], [2]] [[1, 9], [2]] [[1], [2]]
print(a[0] is b[0])   # True
```

> [!tip] 二维列表要单独创建每一行
> `[[0] * 3] * 2` 把同一个行列表引用了两次。用 `[[0] * 3 for _ in range(2)]` 可以得到两行独立的数据。

## 容器与迭代

| 对象 | 写法 | 记忆点 |
| --- | --- | --- |
| 元组 | `()`、`(1,)` | 单元素元组靠逗号区分。不能替换元素，但其中的列表仍可修改 |
| 列表 | `[]`、`[1, 2]` | 有序，可修改，允许重复 |
| 字典 | `{}`、`{"name": "Lin"}` | 按键取值，直接迭代得到键 |
| 集合 | `set()`、`{1, 2}` | 去重，元素要可哈希，遍历顺序没有约定 |

```python
scores = {"Li": 90, "Chen": 86}
for name, score in scores.items():
    print(name, score)
for i, color in enumerate(["Red", "Green"], start=1):
    print(i, color)
```

`for` 从可迭代对象获取迭代器，逐项取值直到结束。对比 [[C++ 迭代器分类|C++ 迭代器]] 和 [[06 循环与终止条件|C 的循环条件]]，注意 Python 普通列表切片与其他库的数组切片可能有不同的复制规则。

参阅 Python 文档中的[浅拷贝与深拷贝](https://docs.python.org/zh-cn/3/library/copy.html)和[数据结构](https://docs.python.org/zh-cn/3/tutorial/datastructures.html)。

---

[[00 知识库导航|知识库导航]]

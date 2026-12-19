---
aliases:
  - "迭代器"
  - "Iterator"
tags:
  - 编程/CPP
---

# C++ 迭代器分类

选算法时先看它要怎样移动和访问元素。**能用 `++it` 走到下一项，未必能用 `it + 5` 直接跳五项。** 这张速查表把原先散落的迭代器截图整理成了可以搜索的文字。

## 五种经典迭代器

| 类别 | 能做什么 | 典型例子 |
| --- | --- | --- |
| 输入 Input | 读取、向前走，可能只能遍历一次 | `std::istream_iterator` |
| 输出 Output | 向目标位置写入 | `std::back_inserter(v)` 返回的迭代器 |
| 前向 Forward | 在输入能力上支持多遍遍历 | `std::forward_list` |
| 双向 Bidirectional | 还能 `--it` | `std::list`、`std::map` |
| 随机访问 Random access | 可做常数时间的加减距离、下标访问 | `std::vector<int>`、`std::deque` |

输出能力要单独判断。只读迭代器即便支持随机访问，也不能通过它修改元素。C++20 还区分**连续迭代器**，例如普通 `vector<int>` 的迭代器指向连续元素，`deque` 的随机访问并不保证连续。

> [!example]- 原图 · 迭代器分类与支持的运算
> ![[Pasted image 20240701105414.png|680]]

## 为什么 list 不能直接用 std::sort

```cpp
#include <algorithm>
#include <iostream>
#include <list>
#include <vector>

int main() {
    std::vector<int> v{3, 1, 2};
    std::list<int> l{3, 1, 2};
    std::sort(v.begin(), v.end());
    l.sort();
    std::cout << v.front() << ' ' << l.front() << '\n';  // 1 1
}
```

`std::sort` 要求随机访问，链表用成员函数 `sort()`。区间 `[begin, end)` 包含起点，不包含终点，空容器的两者相等，不能解引用 `end()`。对照 [[Python 容器与浅拷贝#容器与迭代|Python 的迭代]]。

参考 [C++ 迭代器库](https://en.cppreference.com/w/cpp/iterator.html)。

---

[[00 知识库导航|知识库导航]]

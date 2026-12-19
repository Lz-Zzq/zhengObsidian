---
aliases:
  - "快捷键"
  - "Blender 快捷键"
  - "3D 游标"
tags:
  - 工具/Blender
---

# Blender 游标、吸附与旋转

在默认键位的 **3D 视图**里，想把模型移到某一点，先把游标放到目标，再把选中物体吸附过去。操作前确认鼠标停在 3D 视图内。

## 常用动作

| 目的 | 按键或菜单 | 结果 |
| --- | --- | --- |
| 移动 3D 游标 | `Shift + 鼠标右键` | 游标移到点击位置，物体留在原位 |
| 把游标放到已选物体处 | `Shift + S` → Cursor to Selected | 用当前选区确定游标的位置 |
| 把物体移到游标 | `Shift + S` → Selection to Cursor | 物体模式中，物体原点对齐到游标 |
| 整组移动并保持间距 | `Shift + S` → Selection to Cursor (Offset) | 保持所选对象之间的相对位置 |
| 绕指定轴旋转 | 依次按 `R`、`Z`、`90`、回车 | 绕指定 Z 轴旋转 90°，`Esc` 取消 |

## 让 B 绕 A 转一圈中的四分之一

1. 在物体模式选中 A，`Shift + S` 选择 **Cursor to Selected**。
2. 只选中 B，把顶部的变换轴心点（Transform Pivot Point）设为 **3D Cursor**。
3. 使用全局变换方向，依次按 `R`、`Z`、`90`、回车。B 应绕游标转过 90°。若 B 原在游标正 X 方向，此时应在正 Y 方向。
4. 做完把轴心点改回之前的设置，以免下次旋转仍绕游标。

> [!tip] 吸附之后模型看起来偏了
> 检查物体原点是否偏离几何中心。编辑模式下吸附的是所选顶点等几何元素，效果与物体模式不同。

参考 Blender 手册中的[吸附](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/snap.html)和[旋转](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/transform/rotate.html)。

---

[[00 知识库导航|知识库导航]]

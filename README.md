# 程序化阔叶树 / Procedural Broadleaf Tree

逆光黄金时刻下的一棵茂密阔叶树，每片叶子均为独立建模

![hero](renders/tree_hero.png)

三棵树（阔叶树 / 垂柳 / 欧洲赤松）均由纯 Python 脚本在 Blender 中程序化生成，
**没有任何外部贴图、扫描资产或手工建模**。仓库同时提供生成脚本与成品 `.blend`，
可一键复现完全相同的场景。

---

## 这个仓库里有什么

```
model/broadleaf_tree.blend      完整场景工程（Blender 5.2，Cycles，含材质/灯光/三个机位）
renders/               成品渲染图
scripts/               生成脚本（可参数化复现）
LICENSE                MIT
```

## 场景规格

| 项目 | 数值 |
| --- | --- |
| 树高 | 6.3 m |
| 冠幅 | 8.4 m |
| 网格对象 | 6 个 |
| 场景总顶点数 | 5,364,522 |
| `Forest_Floor` | 90,601 |
| `Grass` | 3,807,570 |
| `Litter` | 114,400 |
| `MistVolume` | 8 |
| `Tree_Bark` | 237,247 |
| `Tree_Leaves` | 1,114,696 |

## 复现方法

需要 **Blender 5.2 或更新版本**（在 [blender.org](https://www.blender.org/download/) 下载）。
无需任何 Python 第三方库，脚本只用 `bpy` 与 `mathutils`。

```bash
# 生成场景并写出 .blend
blender --background --factory-startup \
        --python scripts/build_tree.py -- \
        --rw 2000 --rh 2500 --spp 256 --cam hero --out ./out

# 从已有 .blend 批量出图（hero / trunk / canopy 三个机位）
blender --background out/broadleaf_tree.blend \
        --python scripts/render_all.py -- --out ./renders --rw 2000 --rh 2500 --spp 256
```

### 常用参数

| 参数 | 含义 | 默认 |
| --- | --- | --- |
| `--seed` | 随机种子，決定整棵树的形态 | 各树不同 |
| `--rw` / `--rh` | 渲染分辨率 | 2000 / 2500 |
| `--spp` | 采样数 | 256 |
| `--cam` | `hero` / `trunk` / `canopy` | `hero` |
| `--nomist` | 关闭体积雾 | 关闭雾时加上 |
| `--norender` | 只建模存盘，不渲染 | — |

## 实现要点

### 树皮

主干为 200×128 网格，几何层面直接生成树皮特征：**板根外扩**、**纵向裂隙网络**
（沿高度蜿蜒的沟槽）、**板层噪声**、**树瘤**，另有 7 根枯断枝。
UV 按**顶点**烘焙（单位为米），片元着色器在此之上叠加 Voronoi 裂纹网与分层噪声凹凸。

> 踩坑记录：UV 若按面计算，含半径项的 u 坐标会让同一顶点在上下相邻面取到不同值，
> 纹理在每圈环线横向撕裂，表现为规则"砖墙"格纹。

### 枝条与叶片

递归"延续 + 侧枝"分叉，共 4,485 根枝条。叶片为**喷散式着生**——从枝条侧向伸出而非
沿枝轴堆叠，否则会形成"毛毛虫"式的管状叶幕。每片叶 22 顶点，含中脉隆起、
4 对侧脉浮雕、横向卷曲与杯状横截面。共 50,668 片，每片带独立顶点色（色相/明度随机）。

### 树冠

用带方位起伏的**穹顶包络**约束枝条生长方向，消除顶部尖刺、形成多瓣圆峰；
内层骨架枝负责填实冠心透空。

## 渲染

- 引擎：Cycles，AgX 色彩变换 + Punchy 观感
- 光照：低角度暖色太阳（逆光，制造叶缘透光）、冷色天空补光、地面反弹光、有界体积雾
- 硬件：CPU 即可渲染；脚本会自动探测 `HIP`(AMD) / `CUDA`(NVIDIA) / `ONEAPI` 并启用 GPU
  （开发时在一张 RX 7900 XT 上比 CPU 快约 8.5 倍）

## 许可

MIT，见 [LICENSE](LICENSE)。
`model/*.blend` 使用 [Git LFS](https://git-lfs.github.com/) 存储——Blender 场景文件
通常超过 GitHub 单文件 100 MB 硬上限。克隆前请确保已安装 Git LFS：

```bash
git lfs install
git clone https://github.com/jingce888/blender-tree-broadleaf.git
```

## 致谢

本项目使用 [Blender](https://www.blender.org/)（GPL）创作，场景文件按 MIT 授权发布。

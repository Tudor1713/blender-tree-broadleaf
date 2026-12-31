# 阔叶树 · Broadleaf Tree

[下载完整工程](https://github.com/Tudor1713/blender-tree-broadleaf/releases/latest) · [直接查看脚本](scripts) · [场景规格](#场景规格) · [复现方法](#复现方法)

这棵树的形状从根部开始。树干在贴近地面的位置向外撑开，纵向裂隙沿着分叉延伸。4,485 根枝条逐层展开，50,668 片阔叶从小枝两侧散开，树冠里还能看见透进来的天光。

<p align="center"><img src="renders/tree_hero.png" width="610" alt="阔叶树全景，低角度阳光穿过树冠，地面有草丛与薄雾"></p>

**树高 6.3 m　·　冠幅 8.4 m　·　Blender 5.2　·　Cycles**

| 树皮与主干 | 枝梢与叶片 |
| --- | --- |
| ![树皮近景](renders/tree_trunk.png) | ![树冠细节](renders/tree_canopy.png) |
| 主干近景可以看到树皮的起伏。裂隙直接写进网格，侧光下轮廓也会随之改变。 | 树冠内侧能分辨出叶片朝向和叶片之间的空隙，适合观察逆光下的透射。 |

## 打开场景

下载发行页的 ZIP，解压后打开 [`model/broadleaf_tree.blend`](model/broadleaf_tree.blend)。材质、灯光和三个相机都已放进场景，主视角为 `Cam_Hero`。如果只想看成图，可直接浏览 [renders](renders)。从 Git 克隆时需要 Git LFS，发行页的工程包已包含完整模型。

树木系列　**阔叶树** · [欧洲赤松](https://github.com/Tudor1713/blender-tree-pine) · [垂柳](https://github.com/Tudor1713/blender-tree-willow)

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

### 选择渲染设备

默认使用 `AUTO` 探测可用的 Cycles 后端，找不到受支持的显卡时回退到 CPU。可以在脚本参数末尾添加 `--device CPU` 强制使用处理器，或指定 `HIP`、`OPTIX`、`CUDA`、`METAL`、`ONEAPI`。手动指定的设备不可用时，脚本会列出回退方法。

首次试光可把采样数降到 8，用较小尺寸检查构图。以下命令直接使用已有场景。

```bash
blender -b model/broadleaf_tree.blend -P scripts/render_all.py -- --cam hero --rw 480 --rh 600 --spp 8 --device CPU --out ./preview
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
- 设备选择由 [cycles_device.py](scripts/cycles_device.py) 统一处理，生成场景和批量出图使用相同规则。

## 许可

MIT，见 [LICENSE](LICENSE)。
`model/*.blend` 使用 [Git LFS](https://git-lfs.github.com/) 存储——Blender 场景文件
通常超过 GitHub 单文件 100 MB 硬上限。克隆前请确保已安装 Git LFS：

```bash
git lfs install
git clone https://github.com/Tudor1713/blender-tree-broadleaf.git
```

## 致谢

本项目使用 [Blender](https://www.blender.org/)（GPL）创作，场景文件按 MIT 授权发布。

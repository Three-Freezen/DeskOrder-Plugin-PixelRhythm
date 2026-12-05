# 像素律动 · Pixel Rhythm

**五套律动条像素外观** · [English README](README.en.md)

DeskOrder 播放器「律动模式」的像素外观包：把律动条换成像素方块，5 套可选。
声明式 `appearance` 外观包（`payload.visualizers`）：纯数据、不执行代码、不联网，安装并启用后即时生效，无需重启。

![点阵电平](preview-1.png)

## 五套样式

| # | 样式 | id | 一句话 |
|---|---|---|---|
| 01 | 点阵电平 | `led-matrix` | 点阵屏 + 幽灵格 + 1 格峰值保持（推荐默认） |
| 02 | 像素柱 | `block-stack` | 10 px 实心方块，8 级台阶，无格线 |
| 03 | 抖动阶梯 | `dither-ramp` | 4 色苔绿 + 4×4 有序抖动补半格 |
| 04 | 二值脉冲 | `binary-pulse` | 只有亮与灭，顶端 10 Hz 时间抖动 |
| 05 | 荧光刻度 | `vfd-gauge` | 6×3 分段 + 1 px 辉光，无横贯刻度 |

![五套并排](screenshots/00-overview.png)

### 01 点阵电平 LED MATRIX（`led-matrix`）

6×6 格 / 2 px 隙，100% DPI 下 43 × 14；14 级量化；幽灵格逐格留 5.5% 微光；
峰值保持 600 ms，顶上一格同色暗方块（不再飘一排短横线）。

![点阵电平](screenshots/01-led.png)

### 02 像素柱 BLOCK STACK（`block-stack`）

10×10 格 / 3 px 隙，26 × 8；8 级台阶；只画体块不画格线，顶面亮 2 px、右侧暗 2 px。

![像素柱](screenshots/02-block.png)

### 03 抖动阶梯 DITHER RAMP（`dither-ramp`）

8×4 格 / 4×0；29 × 28；4 色苔绿 + 4×4 有序抖动补半格，行缝 16%。

![抖动阶梯](screenshots/03-dither.png)

### 04 二值脉冲 BINARY PULSE（`binary-pulse`）

4×4 格 / 2×1；57 × 22；只有亮与灭，顶端 1 格按 10 Hz 做时间抖动补半格。

![二值脉冲](screenshots/04-binary.png)

### 05 荧光刻度 VFD GAUGE（`vfd-gauge`）

6×3 格 / 3×4；38 × 16；16 级；1 px、10% 辉光；亮格与幽灵格都逐格分开，没有横贯刻度，外面套 2 px 圆角窗口框。

![荧光刻度](screenshots/05-vfd.png)

## 外壳像素化（默认开）

选中任一像素样式时，播放器外壳跟着像素化：

- **分割线**：1 px 实线 → 3 px 方块 + 2 px 断口
- **控制图标**：矢量描边 → 宿主内置 7×7 像素字形（上一首 / 播放 / 下一首）
- **曲名**：15 → 13.5 px，下面加一行点阵下划线（取该样式色阶最亮档）

三项都在每个 `visualizers/*.json` 的 `chrome` 里，五个样式默认全开，包作者可以按样式关掉任意一项。

| 之前：原生外壳 | 之后：像素外壳（默认） |
|---|---|
| ![原生外壳](screenshots/06-chrome-off.png) | ![像素外壳](screenshots/07-chrome-on.png) |

## 配色

默认使用样式包里的 `palette.ramp`；播放器属性面板里的 **「覆盖样式配色」** 可以让它改吃你自己设的颜色——
单色 / 渐变 / 自动换色都能用，且档位数与包内一致（抖动仍是 4 档、荧光仍是 16 级）。
色阶两端仍可被「封面取色」替换。

| 单色 `#FF8A1F` | 渐变 `#FFC24A → #FF3D9A` |
|---|---|
| ![单色](screenshots/08-colors-single.png) | ![渐变](screenshots/09-colors-gradient.png) |

## 动起来

![点阵电平静态动图](screenshots/demo-led.gif)

![抖动阶梯动图](screenshots/demo-dither.gif)

## 安装

要求 **DeskOrder 1.2.4 或更高版本**（`payload.visualizers` 从这一版开始支持）。

1. 从 [Release](https://github.com/Three-Freezen/DeskOrder-Plugin-PixelRhythm/releases) 下载
   `appearance-pixelbars-1.0.0.dopkg`；
2. 打开 DeskOrder → 插件市场 → **从本地导入…** → 选择这个 `.dopkg`；
3. 确认安装并**启用**外观包；
4. 右键播放器 → **设置** → 「律动条样式」区块 → **律动样式**，从下拉里选一套。

下拉第一项始终是「原始律动条」，随时可以切回；每个播放器实例独立选择。

![属性面板](screenshots/10-panel.png)

停用或卸载外观包：5 项一起从下拉消失，播放器回退内置律动条；已保存的选择会保留，重新启用后自动恢复。

## 细节

- **纯数据**：不加载 DLL、不创建窗口、不读写文件；`permissions` 为空。
- **几何**：像素模式下「单元大小 / 间隙」可调；条数、宽度、圆角由格子推出来，面板里置灰。
- **外壳**：方块分割线 / 像素图标 / 曲名点阵下划线都可以在样式 JSON 里逐项关闭。
- **降级**：宿主低于 1.2.4 时装不上；插件被停用时播放器不报错，直接回退内置条。

## 包内容

```text
appearance-pixelbars-1.0.0.dopkg
├─ plugin.json               kind: appearance / apiVersion 0 / minAppVersion 1.2.4
├─ icon.png                  256×256
├─ preview-1.png             16:10 市场预览（点阵电平）
├─ preview-2.png             16:10 市场预览（抖动阶梯）
├─ README.md
└─ visualizers/              5 个样式 JSON
```

装出来的 key：`pack:three-freezen.pixel-rhythm:<id>`

## 兼容性

- DeskOrder **1.2.4+**，Windows 10/11。
- 外观包 API `apiVersion: 0`，声明式，**不需要签名**，不需要重启。
- 125% DPI 实测：点阵电平 43 × 14（格 8 设备像素 + 隙 2），荧光刻度 39 × 16；无右缘裁切。

## 版本

- **1.0.0** — 首个版本：五套律动条外观 + 外壳像素化 + 可覆盖样式配色。
  条区拆格（幽灵格逐格、峰值同色格、VFD 去横贯刻度）与 125% DPI 取整修复一并包含。

## 开发

- 设计稿 / 生成器 / 实机验收图在宿主仓库 [`UI重构/像素律动/`](https://github.com/Three-Freezen/DeskOrder)；
- 作者向规范见插件社区仓 [`PLUGIN-SPEC.md` §4.2](https://github.com/Three-Freezen/DeskOrder-Plugins/blob/main/PLUGIN-SPEC.md)；
- 重新打包：`plugin-community/tools/build-pixelbars.ps1`（`.dopkg` 就是 `plugin.json` 在根目录的 zip）。

## 许可

Apache-2.0 · 作者：Three-Freezen

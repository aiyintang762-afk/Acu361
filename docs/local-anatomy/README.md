# 局部解剖 · 手太阴肺经（LU）— 试用原型 v0.1

Acu361 目前只有穴位坐标、七层解剖模型和 `nearest_bone`。这个原型在**不改动 Acu361 原数据**的前提下，给「手太阴肺经」11 个穴位（22 点）做了「穴位周围有哪些结构」的局部解剖速查卡。

## 文件

- `lu-local-anatomy.json` — 数据（11 个 LU 穴位 × 6 层最近结构，含中英文名、距离）
- `lu-local-anatomy.html` — 单文件可交互预览，双击用浏览器打开即可（左边选穴位，右边看卡片）
- `../../site/src/local-anatomy-lu.ts` — 同样的数据，供官网的点位信息卡使用
- `../../site/src/ui/explorer.ts` — 已接入：点选 LU 穴位时，信息卡里出现「局部解剖 · 肺经 试用」区块
- `../../site/src/style.css` — 对应样式

## 方法（可复现）

对每个 LU 穴位（取左侧点）：

1. 从 `data/points.json` 取该穴位的 `pos`（mm 坐标）与 `nearest_bone` / `bone_distance_mm`。
2. 读取 `data/body/{muscle,nerve,vessel,bone,ligament,organ}.glb` 的 7 层网格（共 2,812 个命名结构）。
3. 对该层所有顶点，算「穴位坐标 → 顶点」的欧氏距离；按结构（node）取最小，排序取最近 4 个。
4. 右侧穴位左右镜像（原数据集本身左右对称），这里只列左侧计算的结构。

数据里 `distance_mm` 是从穴位坐标到结构表面最近顶点（顶点采样）的**直线距离**，
是几何邻近度（数值会偏大一点点），**不是进针深度**。原数据集也明确说 `bone_distance_mm` 不是进针深度。

## 局限性 / 别当作临床依据

- 只有一具成年男性模型（Z-Anatomy，1709.5 mm），不是个体化解剖。
- 没有经过任何针灸/解剖专家审校；自动算出来的邻近结构有噪声（例如把筋膜或无名小血管排到前面）。
- 只覆盖肺经（11 穴）。其他 13 条经、肺经的子项是后续活儿。
- 仅供学习/研究，不构成医疗建议。
- 数据：Acu361 v1.0.1，CC BY-SA 4.0；人体：Z-Anatomy / BodyParts3D。

## 怎么接入

`site/src/ui/explorer.ts` 的 `renderCard()` 里插入 `${this.localBlock(p)}`，`localBlock()` 仅在 `p.meridian === 'LU'` 时返回「局部解剖 · 肺经 trial」区块。数据由 `site/src/local-anatomy-lu.ts` 静态提供（不需要额外网络请求）。

## 重新生成

生成脚本（在临时工作区，未放入仓库）读取 `data/points.json` + GLB，输出 `lu-local-anatomy.json`、`lu-local-anatomy.html`、`site/src/local-anatomy-lu.ts`。核心是 20 行 numpy 的最近顶点距离计算。

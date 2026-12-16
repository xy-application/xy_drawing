# 绘制几何图形与标注 (DrawShape)

在图像上绘制直线、带箭头指示线、矩形框、圆形、椭圆、自定义多边形闭合区域、质心十字准星与文字标注，支持自定义线条粗细、描边颜色、内部填充色与文本标签。常用于机器视觉识别结果标注、质检排查图生成、操作指引箭头、截图标注圈画与复杂几何图形绘制。

## 权限要求
> 无要求

## 核心特性
- **管道无缝对接**：`points` 坐标属性支持直接引用 `MatchTemplate`、`FindContours`、`FindMultiColor`、`BlobAnalysis` 生成的上下文变量（如 `last_match_rects` 或 `last_match_points`），以及 JSON 数组和多目标管道分隔格式。
- **全图元覆盖**：内置支持直线 (`line`)、箭头 (`arrow`)、矩形框 (`rect`)、正圆 (`circle`)、椭圆 (`ellipse`)、多边形 (`polygon`)、质心十字准星 (`point`/`cross`) 与文字 (`text`)。
- **填充与标注合一**：闭合图形支持半透明或纯色填充底色 (`fill_color`)；支持在目标顶部自动叠加文字标注徽章 (`text_label`)。

## 运行参数

* `image` (Image)：待绘制的目标底图，支持变量引用、文件路径或 Base64。
* `shape_type` (String)：绘制的几何形状种类，支持 `line` (直线)、`arrow` (指示箭头)、`rect` (矩形框)、`circle` (圆形)、`ellipse` (椭圆)、`polygon` (闭合多边形)、`point` / `cross` (质心十字准星)、`text` (文字标注)。
* `points` (String)：几何形状的坐标数据或上游变量引用。直线/箭头为 `"x1, y1, x2, y2"`（多段可用 `|` 分隔）；矩形为 `"x, y, w, h"` 或 `last_match_rects`；圆形为 `"center_x, center_y, radius"`；椭圆为 `"center_x, center_y, rx, ry"`；多边形为分号分隔的顶点列表 `"x1,y1; x2,y2; x3,y3"`；准星为 `"center_x, center_y"` 或 `last_match_points`。
* `color` (String)：轮廓与线条颜色（支持 HEX、RGBA、CSS 名称），默认 `red`。
* `thickness` (Number)：线条像素宽度，默认 `2`。
* `fill_color` (String)：针对闭合图形（矩形、圆形、椭圆、多边形）的内部填充颜色，默认 `transparent` 不填充。
* `text_label` (String)：可选。标注文本内容（用于 `text` 模式或在目标框/点附近附着展示的文本徽章）。
* `output_path` (String)：可选。输出图像保存路径。

## 输出
> 返回绘制完成后的图像对象实体，类型为 `image`。

## 示例

### 示例 1：绘制指示箭头
```json
{
  "image": "$screenshot",
  "shape_type": "arrow",
  "points": "50, 50, 260, 260",
  "color": "#3B82F6",
  "thickness": 3
}
```

### 示例 2：批量矩形框标注质检结果
```json
{
  "image": "$screenshot",
  "shape_type": "rect",
  "points": "$last_match_rects",
  "color": "#00FF00",
  "thickness": 2,
  "fill_color": "rgba(0, 255, 0, 0.15)",
  "text_label": "Defect OK"
}
```

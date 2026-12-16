# 绘制拱形/环形文字 (DrawArcText)

在图像指定圆心与半径的弧线上按角度排列渲染文字，专用于电子公章、印章与圆环标注排版。

## 权限要求
> 无要求

## 运行参数

* `image` (Image)：待绘制的目标底图，支持图像对象变量、文件路径或 Base64。
* `text` (String)：待绘制的文本内容（如公司名称或专用章名称）。
* `center_x` (Number)：圆弧所对应的圆心 X 坐标（像素），默认 `200`。
* `center_y` (Number)：圆弧所对应的圆心 Y 坐标（像素），默认 `200`。
* `radius` (Number)：圆弧半径（像素），默认 `100`。
* `start_angle` (Number)：起始角度（角度），`-180` 为正上方左侧弧线起点，默认 `-180.0`。
* `sweep_angle` (Number)：扫过的弧度角度（角度），默认 `180.0`。
* `font_size` (Number)：字号大小（像素），默认 `20`。
* `font_color` (String)：文字前景色（支持 HEX 或名称），默认 `red`。
* `font_path` (String)：可选。自定义字体文件路径（`.ttf`、`.otf`、`.ttc`）。留空则自动回退至系统字体。
* `output_path` (String)：可选。输出图像保存路径。

## 输出
> 返回渲染弧形文字后的图像对象实体，类型为 `image`。

## 示例
```json
{
  "image": "$seal_canvas",
  "text": "某某科技有限公司",
  "center_x": 150,
  "center_y": 150,
  "radius": 120,
  "start_angle": -190.0,
  "sweep_angle": 200.0,
  "font_size": 22,
  "font_color": "red"
}
```

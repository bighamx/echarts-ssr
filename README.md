## echarts-ssr：在服务端渲染 ECharts 并输出图片

本项目可在 Node.js 环境下使用 ECharts 的 SSR（Server-Side Rendering）能力生成 SVG 与 PNG 图片。你既可以在其他任何程序中使用命令行调用，也可以在 Node 代码中以函数方式调用。

### 环境要求

-   Node.js 16+（Windows/macOS/Linux 均可）
-   已安装依赖：`echarts`、`sharp`

### 安装

```bash
npm i
```

### 调用方法

支持通过 JSON 文件或内联 JSON 传入 ECharts option。

-   从文件读取（推荐）：

```bash
node main.js --optionPath=./option.json --width=800 --height=600 --outDir=./output --outName=mychart --format=both
```

-   内联 JSON（PowerShell 示例）：

```bash
node main.js --option='{"xAxis":{"type":"category","data":["Mon","Tue"]},"yAxis":{"type":"value"},"series":[{"type":"bar","data":[120,200]}]}' --width=800 --height=600 --format=png
```

-   内联 JSON（Windows CMD 示例）：

```bash
node main.js --option="{\"xAxis\":{\"type\":\"category\",\"data\":[\"Mon\",\"Tue\"]},\"yAxis\":{\"type\":\"value\"},\"series\":[{\"type\":\"bar\",\"data\":[120,200]}]}" --format=svg
```

参数说明：

-   `--optionPath` 或 `--option`：二选一，ECharts option 来源
-   `--width`、`--height`：画布尺寸，默认 `400x300`
-   `--outDir`：输出目录，默认 `./output`
-   `--outName`：输出文件名（不含后缀），默认 `chart`
-   `--format`：`svg` | `png` | `both`，默认 `both`

### NodeJS 调用

```js
const { renderEChartToFiles, renderEChartToBuffers, renderOptionToSVG } = require('./main');

// 写文件
await renderEChartToFiles({
    option, // ECharts 配置对象
    width: 800,
    height: 600,
    formats: ['svg', 'png'],
    outDir: './output',
    outName: 'mychart',
});

// 获取内存 Buffer（无需落盘）
const { svg, png } = await renderEChartToBuffers({
    option,
    width: 800,
    height: 600,
    formats: ['png'],
});

// 仅获取 SVG 字符串
const svgStr = renderOptionToSVG(option, 800, 600);
```

### 示例参数文件：`option.json`

项目已内置一个最小示例（柱状图）：

```json
{
    "xAxis": { "type": "category", "data": ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"] },
    "yAxis": { "type": "value" },
    "series": [{ "type": "bar", "data": [120, 200, 150, 80, 70, 110, 130] }]
}
```

### 示例输出图片

-   PNG 示例：![chart.png](output/chart.png)
-   SVG 示例：![chart.svg](output/chart.svg)

> ```bash
> node main.js --optionPath=./option.json --format=both
> ```

### 许可证

本项目采用 [Selective Freedom License (SFL) v2.0](https://github.com/bighamx/MIT-NoHuawei) 授权，详见 [LICENSE](LICENSE)。

<!-- sfl-2.0-license -->
## License / 许可证

Original work owned by this project's copyright holders is licensed under [Selective Freedom License (SFL) v2.0](LICENSE). Third-party code, assets, dependencies, and submodules retain their respective licenses and notices.

本项目版权所有者拥有并有权授权的原创内容采用 SFL v2.0；第三方代码、素材、依赖及子模块继续遵循各自许可证与版权声明。

SFL v2.0 excludes Huawei and Anthropic as defined in LICENSE and requires downstream preservation of those exclusions. Combining MITNC-1.0 material requires retaining its license and notices as well (Section 4.4). Earlier copies keep their original grants.

SFL v2.0 排除 LICENSE 定义的华为与 Anthropic，并要求下游保留排除条款。与 MITNC-1.0 材料组合时，还须保留其许可证和声明（第 4.4 节）；旧副本此前已获授的许可不受影响。

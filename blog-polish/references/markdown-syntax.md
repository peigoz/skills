# 博客支持的 Markdown 扩展语法

博客基于 VitePress（`@sugarat/theme` 主题），除标准 Markdown 外还支持下面的扩展语法。润色改写时：**已有的这类语法原样保留**（红线：代码块、命令、配置一字不动），需要新增示例、容器、图表时按这里的写法来。

## 1. 代码示例：优先 Node.js / Rust，多方案用 code-group

写代码示例时优先给 Node.js 和 Rust 两种实现；同一操作有多种写法（包管理器、语言、版本）时用 `:::code-group` 分块，别堆成一长串代码块：

````md
:::code-group
```js [Node.js]
import { readFile } from 'node:fs/promises'
console.log(await readFile('a.txt', 'utf8'))
```
```rust [Rust]
fn main() {
    println!("{}", std::fs::read_to_string("a.txt").unwrap());
}
```
:::
````

安装命令这类「同一步骤多种包管理器」的场景同样适用：

````md
:::code-group
```sh [npm]
npm create @sugarat/theme@latest
```
```sh [yarn]
yarn create @sugarat/theme
```
```sh [pnpm]
pnpm create @sugarat/theme
```
```sh [bun]
bun create @sugarat/theme
```
:::
````

方括号里是 tab 标题，必须写在语言标识后。VitePress 官方文档写作 `::: code-group`（带空格），本博客沿用上面的无空格写法。

## 2. 任务列表

由 `markdown-it-task-checkbox` 渲染，用来列 TODO、清单、进度：

```md
* [ ] 🥔 TODO
* [ ] 真不戳
* [x] 内置任务列表
```

`[ ]` 未完成，`[x]` 已完成。`*` 换成 `-` 同样有效。

## 3. 时间线 timeline

按日期分块记录进展，一节一个容器，日期写在容器名后：

```md
::: timeline 2023-05-24
- **do some thing1**
- do some thing2
:::

::: timeline 2023-05-23
do some thing3
do some thing4
:::
```

容器内部就是普通 Markdown，可加粗、可列表。适合版本迭代、项目复盘类内容。

## 4. tabs 面板

局部并列内容（多平台、多方案对比）用 tabs，`==` 后面是 tab 标题：

```md
:::tabs
== tab a
a content
== tab b
b content
:::
```

和 `code-group` 的分工：`code-group` 只放代码，tabs 放任意正文内容。

## 5. Mermaid 图表与数学公式

结构、流程、分类、决策、时序、状态流转直接写 mermaid 代码块（零生成成本；范本里这类图全用 mermaid，AI 手绘信息图只用于开头场景图与概览图，见 SKILL.md 的配图策略）。除流程图外还支持时序图 `sequenceDiagram`、甘特图 `gantt`、状态图 `stateDiagram-v2`、类图、饼图等 Mermaid 原生类型。

**范本写法**（来自《关于Agent上下文压缩的一些事》《谈谈我对Agent的理解》，照这个风格画）：

- 节点文字用中文短语，方框标签必须加引号 `["..."]`，多行用 `<br/>` 换行；
- 判断用菱形 `{"..."}`，分支加标签 `-->|不够|`；方向按语义选 `flowchart LR / TD / TB`；
- 不写 `style` / `classDef`，配色交给 VitePress 主题；
- 每张图紧跟说明它的段落，一段流程/分类配一张图。

````md
```mermaid
graph LR
    A["上下文接近阈值"] --> B["Layer1 Microcompact：清理旧工具结果"]
    B --> C{"空间够了？"}
    C -->|不够| D["Layer2 Snip：砍掉老消息"]
    C -->|够了| G["继续对话"]
```
````

````md
```mermaid
flowchart LR
    M["Memory"] --> T["按时效性"]
    T --> T1["长期记忆<br/>user / feedback / project / reference"]
    T --> T2["短期记忆<br/>当前 session、TTL 过期、队列 FIFO"]
```
````

````md
```mermaid
sequenceDiagram
    participant Main as 主循环
    participant Fork as Fork 子线程
    Main->>Fork: Fork 子线程处理待压缩消息
    Note over Main: 主循环继续响应用户
    Fork-->>Main: 返回摘要
```
````

纯文本示意（prompt 模板、压缩后的消息结构等）用 ```txt 代码块，范本里两篇都这么用。

数学公式不是 Mermaid，由 `markdown-it-mathjax3` 单独渲染：行内用 `$a \ne 0$`，块级用 `$$ ... $$`：

```md
当 $a \ne 0$ 时，方程有两个解：
$$ x = {-b \pm \sqrt{b^2-4ac} \over 2a} $$
```

## 6. 自定义锚点

标题末尾加 `{#id}` 指定锚点，便于站内跳转、避开中文标题自动生成的锚点：

```md
# 使用自定义锚点 {#my-anchor}
```

链接写作 `[跳转](#my-anchor)`。已有锚点不要改动，会打断外部引用。

## 7. 自定义容器

内置 `info` / `tip` / `warning` / `danger` / `details` 五种，容器名后跟的文字是自定义标题：

```md
::: info
This is an info box.
:::

::: danger STOP
危险区域，请勿继续
:::
```

`details` 默认折叠，用来收纳一大串内容（长代码、长日志、附录），避免正文被撑开：

````md
::: details 点我查看代码
```js
console.log('Hello, VitePress!')
```
:::
````

用法提示：注意事项/警告用 `warning` / `danger`，补充说明用 `tip` / `info`，参考资料容器也常用 `info`（见 style-guide.md 的结构表）。

## 8. 代码块增强（VitePress 原生）

紧跟语言标识或写在行尾注释里，都用 `//` 形式的注释标记（Node.js / Rust 恰好都是 `//`）：

| 能力 | 写法 |
|---|---|
| 行高亮 | 语言后加 `{4}` 或 `{1,4,6-8}`；也可在行尾写 `// [!code highlight]` |
| 聚焦 | 行尾 `// [!code focus]`；连续多行 `// [!code focus:3]` |
| 颜色 diff | 删除行 `// [!code --]`，新增行 `// [!code ++]` |
| 错误 / 警告 | `// [!code error]`、`// [!code warning]` |
| 行号 | `:line-numbers`、`:line-numbers=2`（起始行号）、`:no-line-numbers` |

组合示例：

````md
```js{1,4-6}
import { readFile } from 'node:fs/promises' // [!code focus]
export async function main() {
  const old = 'removed' // [!code --]
  const text = await readFile('a.txt', 'utf8') // [!code ++]
  console.log(text) // [!code highlight]
}
```
````

## 参考

- VitePress Markdown 扩展官方文档：<https://github.com/vuejs/vitepress/blob/main/docs/en/guide/markdown.md>（容器、锚点、任务列表、数学公式、代码块增强均为原生能力）
- 本博客使用 `@sugarat/theme` 主题，`tabs`、`timeline` 等扩展容器以主题支持为准；改写时优先照抄同目录既有文章的写法。

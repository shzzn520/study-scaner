# study-scaner

项目答辩资料与前端动效组件集合。

## 目录结构

```
.
├── defense_points.html              # 双人答辩知识点提纲（单页海报式排版，800px 宽）
├── 双人答辩知识点提纲.png            # 上述提纲的渲染长图
├── 答辩口头稿_组长+组员.md           # 答辩口头稿（组长 2'00" + 组员，总 3'40"）
└── rb_new/                          # React 动效组件
    ├── ShinyText.jsx / ShinyText.css # 流光文字动效
    └── ClickSpark/ClickSpark.jsx     # 点击火花粒子动效
```

## 使用说明

- **提纲**：浏览器直接打开 `defense_points.html`，或查看 `双人答辩知识点提纲.png`。
- **口头稿**：按每分钟约 240 字排练；`【】`内为动作提示不念，斜体句为可删句。
- **组件**：`rb_new/` 下为独立 React 组件，可直接拷贝到项目中使用。

## 技术栈

- HTML + CSS（纯静态，无构建依赖）
- React（JSX 组件）
- Markdown（文档）

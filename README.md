# study-scaner

> 个人开源仓库 · 两个可直接取用的 React 动效组件
>
> Zero-dependency React animation components — copy the file, use it, done.

![项目总览](docs/overview.png)

## 特性

- **零运行时依赖**：只依赖 React，不引入任何动画库、样式库
- **复制即用**：没有构建配置约束，下载单个文件即可接入现有项目
- **参数化程度高**：ShinyText 18 个 Props、ClickSpark 20 个 Props，覆盖常见调参需求
- **尊重系统偏好**：检测到 `prefers-reduced-motion: reduce` 时自动降级为静态或短动画
- **省电**：ShinyText 在元素离开视口时通过 `IntersectionObserver` 停止 `requestAnimationFrame`

## 目录结构

```
study-scaner/
├── rb_new/                     # 组件源码（取用目标）
│   ├── ShinyText.jsx           # 流光文字
│   ├── ShinyText.css           # 流光文字的样式依赖（必须一起拷贝）
│   └── ClickSpark/
│       └── ClickSpark.jsx      # 点击火花
├── docs/                       # README 配图
└── （仓库根目录另有答辩提纲等学习资料，与组件无关，可忽略）
```

## 效果预览

### ShinyText · 流光文字

![ShinyText 效果](docs/shinytext.png)

### ClickSpark · 点击火花

![ClickSpark 四种形态](docs/clickspark.png)

> 两张预览图均由组件源码中的渐变 / 粒子绘制算法计算后渲染，取动画过程中的一帧。

## 快速取用

**方式一：克隆整个仓库**

```bash
git clone https://github.com/shzzn520/study-scaner.git
# 直接把 rb_new/ 下的文件拷进你的项目（ShinyText 的 CSS 需一起拷贝）
```

**方式二：只取需要的文件**

打开对应文件页面，点右上角 `Raw` 另存；或直接下载 `rb_new/ShinyText.jsx` + `rb_new/ShinyText.css`（流光文字）、`rb_new/ClickSpark/ClickSpark.jsx`（点击火花）。

---

## ShinyText

光带沿指定角度扫过文字，文字本色与高光色按 sRGB 线性空间混合，实现金属流光质感。核心实现是 `background-clip: text` + 动态 `linear-gradient`，不产生额外 DOM 节点（`glow > 0` 时额外一层模糊副本）。

```jsx
// 基础用法：默认循环流光
import ShinyText from './rb_new/ShinyText';

export default function Title() {
  return <ShinyText text="Shiny Text" />;
}
```

```jsx
// 进阶：冷色高光 + 双层光带 + 辉光，悬停时暂停
import ShinyText from './rb_new/ShinyText';

export default function Hero() {
  return (
    <h1>
      <ShinyText
        text="Reusable Components"
        color="#5b6b80"        // 文字本色
        shineColor="#38bdf8"   // 扫过的高光色
        angle={95}             // 光带角度
        shineWidth={26}        // 光带宽度
        softness={0.45}        // 边缘柔和度
        bands={2}              // 光带层数
        glow={0.55}            // 辉光强度
        speed={2.4}            // 扫过一次耗时（秒）
        delay={0.6}            // 循环间隔（秒）
        pauseOnHover           // 悬停暂停
      />
    </h1>
  );
}
```

### Props

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` / `children` | `ReactNode` | — | 显示内容，`children` 优先 |
| `color` | `string` | `#b5b5b5` | 文字本色 |
| `shineColor` | `string` | `#ffffff` | 高光色 |
| `speed` | `number` | `2` | 光带扫过一次的秒数（最小 `0.1`） |
| `delay` | `number` | `0` | 每轮之间的间隔秒数 |
| `angle` | `number` | `120` | 光带角度（`deg`） |
| `shineWidth` | `number` | `40` | 光带宽度，取值 `2–200` |
| `softness` | `number` | `0.8` | 高光边缘柔和度，`0` 硬边、`1` 全软 |
| `bands` | `number` | `1` | 光带层数，取值 `1–3` |
| `glow` | `number` | `0` | 辉光强度 `0–1`，大于 0 时额外渲染一层模糊副本 |
| `direction` | `'left' \| 'right'` | `'left'` | 扫过方向 |
| `easing` | `'smooth' \| 'linear' \| 'snappy'` | `'smooth'` | 扫动缓动 |
| `trigger` | `'loop' \| 'hover' \| 'view'` | `'loop'` | 触发方式：循环 / 悬停 / 进入视口一次 |
| `yoyo` | `boolean` | `false` | 往返扫动（尾部回扫） |
| `followPointer` | `boolean` | `false` | 光带跟随指针位置（弹簧跟随） |
| `pauseOnHover` | `boolean` | `false` | 指针悬停时暂停 |
| `disabled` | `boolean` | `false` | 关闭动画，退化为纯色文字 |
| `className` / `style` | — | — | 透传到根节点 `<span>` |

---

## ClickSpark

在容器内按下鼠标左键，于指针坐标生成一簇粒子并逐帧绘制，动画结束后自动移除对应 `<canvas>`，不会累积 DOM。支持四种形态、扩散角度、重力、辉光与圆环。

```jsx
// 基础用法：整块区域点击出火花
import ClickSpark from './rb_new/ClickSpark/ClickSpark';

export default function Panel() {
  return (
    <ClickSpark
      sparkColor="#7dd3fc"   // 粒子颜色，可传数组随机取色
      sparkCount={8}         // 每簇粒子数
      sparkRadius={30}       // 扩散半径
      shape="line"           // line | streak | dot | star
      duration={500}         // 动画时长（毫秒）
    >
      <button>点我</button>
    </ClickSpark>
  );
}
```

```jsx
// 进阶：多色随机 + 下坠重力 + 圆环，并通过 ref 手动触发
import { useRef } from 'react';
import ClickSpark from './rb_new/ClickSpark/ClickSpark';

export default function Card() {
  const sparkRef = useRef(null);

  return (
    <ClickSpark
      ref={sparkRef}
      sparkColor={['#fbbf24', '#f472b6', '#7dd3fc']} // 多色随机
      shape="star"
      sparkCount={12}
      gravity={0.35}   // 粒子下坠
      glow={0.6}
      ring             // 附加扩散圆环
      layer="back"     // 画布置于内容下层
    >
      <div className="card">内容</div>
    </ClickSpark>
  );
}

// 在任意位置手动触发一次火花（坐标相对容器左上角，省略则取中心）
// sparkRef.current.spark(120, 80);
```

### Props

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `sparkColor` | `string \| string[]` | `#fff` | 粒子颜色，数组时每颗随机取色 |
| `sparkSize` | `number` | `14` | 粒子尺寸（线段长度 / 星芒半径基准） |
| `sparkRadius` | `number` | `30` | 扩散半径 |
| `sparkCount` | `number` | `8` | 每簇粒子数，取值 `1–64` |
| `sparkWidth` | `number` | `2` | 线宽 / 点半径基准，最小 `0.5` |
| `duration` | `number` | `500` | 动画时长（毫秒），最小 `60` |
| `easing` | `'ease-out' \| 'linear' \| 'ease-in' \| 'ease-in-out' \| 'spring'` | `'ease-out'` | 位移缓动 |
| `extraScale` | `number` | `1` | 半径倍率 |
| `shape` | `'line' \| 'streak' \| 'dot' \| 'star'` | `'line'` | 粒子形态 |
| `randomness` | `number` | `0.2` | 角度 / 射程 / 尺寸随机度，`0–1` |
| `gravity` | `number` | `0` | 重力系数，`0` 为无下坠 |
| `spread` | `number` | `360` | 扩散角度范围 `0–360`，小于 360 时为扇形 |
| `direction` | `number` | `0` | 扇形主方向角度 |
| `glow` | `number` | `0` | 辉光强度 `0–1` |
| `ring` | `boolean` | `false` | 是否附加一次扩散圆环 |
| `layer` | `'front' \| 'back'` | `'front'` | 画布位于内容上层或下层 |
| `disabled` | `boolean` | `false` | 关闭特效 |
| `className` / `style` / `children` | — | — | 透传，容器默认 `width/height: 100%` |
| `ref` | `{ spark(x?, y?): void }` | — | 命令式触发一次火花 |

触发说明：鼠标左键走 `pointerdown`；触屏与键盘触发走 `click`，键盘触发时以元素中心为落点。

---

## 兼容性与注意事项

- **React 版本**：18 及以上；文件头部带 `'use client'`，可直接用于 Next.js App Router
- **样式导入**：`ShinyText.jsx` 内部 `import './ShinyText.css'`，需要打包器支持 CSS 导入（Vite / Next / CRA 均可）
- **服务端渲染**：两个组件均在 `useEffect` 内访问 `window`，SSR 下不会报错，但首屏无动画
- **无障碍**：检测 `prefers-reduced-motion: reduce` 后，ShinyText 退化为静态纯色、ClickSpark 保留一次短促火花
- **性能**：ShinyText 只改 `backgroundImage`，不触发重排；ClickSpark 单页最多同时保留 32 簇粒子，超出按先进先出回收

## 仓库中的其他资料

以下文件与组件无关，属个人学习记录，可忽略：

- `defense_points.html` / `双人答辩知识点提纲.png`：答辩知识点提纲（单页排版 + 长图）
- `答辩口头稿_组长+组员.md`：答辩口稿

## License

[MIT](LICENSE) © 2026 shzzn520

可自由用于商业项目、二次修改与再分发，保留版权声明即可。

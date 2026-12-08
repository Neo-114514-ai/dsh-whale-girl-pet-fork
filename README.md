# dsh-whale-girl-pet（碰撞反弹 fork）

住进 **DeepSeek Harness Web** 界面里的 Q 版鲸鱼女仆桌宠 —— 这是
[yanzwzz/dsh-whale-girl-pet](https://github.com/yanzwzz/dsh-whale-girl-pet) 的**个人 fork**，
只做了一件事：**把她变成一个会弹的球**。

> 上游：MIT 许可，作者 yanzwzz。上游完整功能说明见 [README.upstream.md](README.upstream.md)。

---

## 这个 fork 加了什么

| # | 改动 | 说明 |
|---|---|---|
| 1 | **边缘限制（橡皮筋）** | 拖到窗口边缘不会再"硬停在边界上"，而是像橡皮筋一样还能再拉出一点点（阻尼 0.32，最多 26px） |
| 2 | **松手弹回** | 松手时从越界位置弹回安全区（`easeOutBack`，带一点过冲），任何一条边都一样；停下时离边缘留 8px |
| 3 | **碰撞反弹（甩出去）** | 松手时还带着速度就把她甩出去：每帧积分位置，撞到视口四边按弹性系数反弹，摩擦减速，最后落地停住。轻放不受影响 |
| 4 | **UI 缩放补偿** | 修了「宠物比鼠标跑得快、能拖出窗口」：`dsh-plugin-ui-zoom` 在 `<html>` 上设的 `zoom` 会把 `left/top` 一起放大，现在给她反向缩放，**样式 px == 屏幕 px** |
| 5 | **顺手改的两处** | 拖到边缘不再自动"贴边偷看"（改为弹回；贴边偷看仍可通过「隐藏宠物」开关使用）；自动漫游撞到左右边界会掉头而不是干站着 |

## 行为细节

- **轻放**：松手速度 < 250 px/s → 和原来一样，夹进安全区原地放下。
- **甩出去**：> 250 px/s → 按松手瞬间的速度飞出，撞墙保留 62% 速度并沿法线反射，连续反弹直到速度 < 20 px/s 或飞满 6 秒。
- **飞行中抓她**：惯性立刻停住，把当前位置落回 `left/top` 并同步给 React，不会瞬移回起点。
- **飞行只改 `transform`**：不动 `left/top`，React 因换动画/轮询重渲染时不会把她拽回起点。
- **`prefers-reduced-motion`**：系统开了"减少动态效果"时不做惯性飞行（只保留边缘夹取）。

## 可调参数

都在 `lib/client.js` 顶部（改完**重启 DSH** 生效）：

```js
// 边缘
const EDGE_BOUNCE_INSET    = 8;     // 停下时离视口边缘的留白（px）
const EDGE_OVERSHOOT_MAX   = 26;    // 橡皮筋最大越界（px）
const EDGE_OVERSHOOT_RATIO = 0.32;  // 越界阻尼：指针越界 1px，她只跟 0.32px
const EDGE_BOUNCE_MS       = 380;   // 弹回时长（ms）
const EDGE_BOUNCE_BACK     = 1.25;  // easeOutBack 过冲系数（越大越"弹"）

// 碰撞反弹
const FLING_MIN_SPEED   = 0.25;  // 多快才算"甩"（px/ms）
const FLING_MAX_SPEED   = 4.5;   // 速度上限，防瞬移
const FLING_SAMPLE_MS   = 90;    // 用最近 90ms 的指针轨迹估速度
const FLING_FRICTION    = 0.972; // 摩擦：越大飞得越远
const FLING_RESTITUTION = 0.62;  // 撞墙弹性：1 = 完全弹回，0 = 撞墙就停
const FLING_STOP_SPEED  = 0.02;  // 低于它落地
const FLING_MAX_MS      = 6000;  // 最长飞行时间
```

参考手感（1200×900 窗口、260px 宠物、初速 3 px/ms 往右上甩）：约 2.7 秒、撞两次墙后停在界内。

## 安装

**从 GitHub 装（需要本仓库地址）：**

```sh
dsh plugin --profile desktop add github:Neo-114514-ai/dsh-whale-girl-pet-fork
```

**或本地目录装：**

```sh
dsh plugin --profile desktop add /path/to/dsh-whale-girl-pet-fork
```

装完**完全退出 DSH 再启动**（客户端 bundle 是启动时载入内存的，只刷新页面不够）。

## 兼容性

- 实测：**DSH Desktop 0.2.1-rc.2**（Electron 44 / Chromium）、Windows 11。
- 上游 `peerDependencies` 未改动（`@deepseek-ai/*` 的 `^0.2.0-rc.1` 线，DSH ≥ 0.2.0 会对不满足的 bundle 做预检拒绝）。
- 修改的只有 `lib/client.js`（客户端半侧）；宿主半侧 `lib/index.js` 与上游一致。

## 许可与致谢

- 本仓库沿用上游 **MIT** 许可，见 [LICENSE](LICENSE)。
- 上游作者：**yanzwzz**（https://github.com/yanzwzz/dsh-whale-girl-pet）。
- 动画素材（`assets/`）来自上游，未做改动。
- 本 fork 的改动（边缘限制 / 反弹 / 碰撞反弹 / 缩放补偿）同样以 MIT 发布。

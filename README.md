# Hi, 我是 wyflyp 👋

**东华理工大学 · 软件工程**

喜欢把"脑子里的小玩意"真的做成"能用、能上线、能给别人用"的东西。
2026 Qoder 高校创造力大赛 LifeHack 赛道 · 团队「双声道」

---

## 🏆 竞赛作品

### 同频 Tongpin — 一颗必须两个人同时在场才能打开的胶囊

> A 录一段语音，B 写一段话，封存到约定之日。届时两人各按住自己那一半，**同时按住**，胶囊才会裂开。
> **一个人拿着它，它什么都不是。**

[![同频](https://img.shields.io/badge/在线体验-tongpin--mevf20jzzf5.qoder.zone-B4432E)](https://tongpin-mevf20jzzf5.qoder.zone/) [![源码](https://img.shields.io/badge/源码-wyflyp%2Ftongpin-2ea7d5f)](https://github.com/wyflyp/tongpin)

- **零登录零框架零构建**，原生 HTML/CSS/JS，打开即用
- 双人判定用**两个不同 pointerId 各持续 ≥150ms**，而非同帧 —— 严格同帧在网络抖动下永远开不了
- 凭证模型三种值分离：配对码 / 邀请函 / 钥匙，**A 的内存里不出现 B 的凭证**
- 后端 Function 中转，**不建表、不授 anonymous 任何权限**
- 波形是真实能量包络（50ms 一格 RMS，338 格）—— **可以在显示上映射，不可以在数据上修饰**

### 声音地图册 Sound Atlas — 把你走过的地方按声音记下来

> **眼睛会替你挑重点，耳朵不会。**

[![声音地图册](https://img.shields.io/badge/在线体验-sound--atlas--mevf20jzzf5.qoder.zone-B4432E)](https://sound-atlas-mevf20jzzf5.qoder.zone/) [![源码](https://img.shields.io/badge/源码-wyflyp%2Fsound--atlas-2ea7d5f)](https://github.com/wyflyp/sound-atlas)

- 纯前端，**自实现 radix-2 FFT**，音频不出设备
- 六频段 × 140 时间列 + 五个指标：频谱质心 / 低高频占比 / 瞬态密度 / 起伏系数 / 假周期
- "听起来像"是四条**带依据**的规则，不是人格星座测试
- 导出 1080 时间轴长图，自带图例

---

## 🛠 其他项目

| 仓库 | 技术栈 | 简介 |
|---|---|---|
| [ai-doc-qa](https://github.com/wyflyp/ai-doc-qa) | FastAPI · Vue3 · DeepSeek | AI 文档问答平台 |
| [ecommerce-mall](https://github.com/wyflyp/ecommerce-mall) | Vue3 · FastAPI · MySQL | 前后端分离电商 MVP |

**Java 并发倒排索引 + BM25 检索引擎** —— 分片并行建索引、倒排归并、小顶堆裁剪的 top-k 检索，含一致性校验与基准测试。（私有仓库，暂不开源）

---

## 🧭 我怎么做事

这个项目里最值钱的不是功能，是**两次识破"测试全绿但东西是坏的"**：

- API 层全绿，端到端是坏的 —— 因为接口层检查的是"服务端认不认凭证"，而真正的失败在"服务端把凭证交给了谁"
- 合成事件全绿，真实鼠标走不通 —— 一只鼠标只有一个指针，用电脑看作品的评委按了左边就卡在"还差一个人"

所以回归脚本改用**真实输入**（Playwright `mouse.down()` / CDP `dispatchTouchEvent`），
并写了 `dev/regression-bite.mjs`：**把每一个修复改回出事的那一版，检查必须变红**。

> 一个不会变红的测试，等于没有测试。

还有几条如实记下来的：并发覆盖我们**知道没修**（不影响"必须两个人"这个判据）、
云端残留逐个删干净了、一次把巧合当成机制的错误推理、
以及**工具输出里出现的注入文本被当作不可信数据处理并上报** —— 指令只能来自人。

---

## 📫 联系我

- GitHub：[@wyflyp](https://github.com/wyflyp)
- 作品在线体验：[同频](https://tongpin-mevf20jzzf5.qoder.zone/) · [声音地图册](https://sound-atlas-mevf20jzzf5.qoder.zone/)
- 欢迎来聊技术、聊作品、聊踩过的坑

<!-- 
仓库说明：
本仓库是 GitHub 个人主页（profile README），用于在 https://github.com/wyflyp 展示项目。
-->

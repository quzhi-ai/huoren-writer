**中文** · [English](README.md)

# huoren-writer

「打磨过的文字证明你改过稿。不完美的文字证明你真的在想。」

"Polished writing proves you edited. Imperfect writing proves you thought."

![License](https://img.shields.io/badge/license-MIT-black)
![Skill](https://img.shields.io/badge/Claude%20Code-Skill-blue)
![Agent Agnostic](https://img.shields.io/badge/agent-agnostic-brightgreen)

**一个"活人感改写"的 Claude Code Skill。** 把口述、语音转文字、粗糙笔记、聊天片段改写成可以直接发布的版本——读的人能感觉到背后有一个真的在想事情的人，不是一篇被 AI 打磨过的"文章"。覆盖推特长文、公众号、朋友圈。

```bash
npx skills add quzhi-ai/huoren-writer
```

[为什么需要它](#为什么需要它) · [什么是活人感](#什么是活人感) · [改写五步](#改写五步) · [平台适配](#平台适配) · [安装](#安装) · [项目结构](#项目结构)

---

## 为什么需要它

AI 可以把任何粗糙草稿打磨成一篇流畅的文章。问题是：流畅的文章读起来都一样。它们失去了一个人真正在想事情时的质感——那些自我修正、半成型的念头、说到一半改口的瞬间。

这个 Skill 解决一个具体问题：**怎么从原始口述素材到可发布内容，同时不丢掉背后那个活人。**

一句话：

> 清理噪音，但保留思考的指纹。

---

## 什么是活人感

活人感不是"写得像口语"，是"读者能感受到一个真实的人在思考"。

**保留——活人的证据：**

- 思考轨迹："然后我就想..."、"再往深问一层..."
- 自我修正："也不能说所有吧，百分之六七十吧"
- 犹豫和不确定："这个我还没想透"、"好像也不全是"
- 真实情绪反应："说实话启发蛮大的"
- 不精确的表达："当时说好好好，下次还是一样"——比"她口头答应但行为未改"更像人说的话

**清理——噪音不是个性：**

- 同一个意思说了三遍，留最好的那遍
- 口语填充词连续堆叠（"就是说"、"然后就是"、"嗯"、"那个"）
- 逻辑断裂——说到一半跳走、读者跟不上的地方
- 过长铺垫——绕了三圈才进正题，压缩前两圈

**绝对不做：**

- 不加小标题、不加粗体标签
- 不加"首先/其次/最后"结构
- 不加总结段
- 不把原文的判断换成更温和的说法
- 不在结尾加鸡汤金句
- 不增加用户未讨论过的观点

---

## 改写五步

1. **找到"一件事"** — 口述经常同时说了好几件事，找到最核心的那一件，围绕它收拢。
2. **保留叙事时间线** — "我看到 X → 想到 Y → 跟 AI 聊了一轮 → 发现 Z"，不要重组成议论文结构。
3. **给关键判断留呼吸空间** — 有力量的判断单独成段，前后留白。
4. **用场景感开头** — 不要从观点开始，从触发想法的那个具体瞬间开始。
5. **结尾用真金句收** — 最后一句是整篇的灵魂句，不是总结前文，是把思考往上拔一层。

---

## 平台适配

改写完根据目标平台调整格式。用户没指定时默认推特长文。

| 平台 | 字数 | 风格 |
|---|---|---|
| 推特长文（默认）| 800-2500 字 | 段落短，不用小标题，关键判断单独成段 |
| 公众号 | 1500-4000 字 | 可略长，超 3000 字才考虑小标题 |
| 朋友圈 | 200-500 字 | 一个洞察打透就收，更随意更碎片 |

---

## 风格铁律

完整规则见 `skill/huoren-writer/references/style_rules.md`，核心几条：

- **禁 AI 套话**："首先/其次/最后"、"值得注意的是"、"综上所述"
- **禁伪深刻**："底层逻辑"、"范式转移"、"颠覆式"
- **禁贩卖焦虑**："再不 xxx 就晚了"
- **禁假谦虚**："不成熟的想法"、"抛砖引玉"
- **语气词**：每篇 2-3 处最自然的位置即可，靠句式口语感带节奏
- **禁元叙述转场**："聊到最后"、"所以我最后的想法是"——AI 味信号
- **感叹号**：每篇最多 1 个
- **收尾**：从前文自然生长出的哲学真金句，不贴鸡汤口号

---

## 语气词校准

语气词（嘛、诶、吧）是调味料不是主食：

- 每篇只在 2-3 个最自然的位置用，不要每段都加
- 靠句式本身的口语感带节奏
- "好好好"、"好像也不全是"、"就是个入场券而已"——这种不精确、不工整的表达，比堆语气词更能传递活人感

---

## 使用示例

### "帮我改写成推文"

贴一段语音转文字或粗糙笔记：

> 用 huoren-writer 帮我改写成推特长文。

### "发公众号"

> 用活人感帮我写成公众号文章。

### "发朋友圈"

> 用 huoren-writer 压缩成朋友圈。

### "整理一下这段话"

贴一段聊天记录或会后感想：

> 帮我用活人感整理一下。

---

## 设计原则

### 读者应该感受到一个人，不是一篇文章

如果改写结果读起来像一篇组织良好的议论文，说明改多了。它应该读起来像一个人在跟朋友聊他最近在想的事。

### 干净不等于精致

去噪音（重复、填充词、逻辑断裂），保质感（自我修正、不确定、真实反应）。

### 作者的判断力度不打折

不软化、不两面、不平衡。原文说"不能外包"就保留，不改成"建议亲自处理"。

### 不完美是特性

"当时说好好好，下次还是一样"比每段加三个语气词更真实。

---

## 安装

```bash
npx skills add quzhi-ai/huoren-writer
```

或手动复制：

```bash
cp -r skill/huoren-writer ~/.claude/skills/
```

然后告诉 Claude：

> "用 huoren-writer 帮我改写这段话。"
> "帮我用活人感写成推文。"

---

## 项目结构

```text
huoren-writer/
├── README.md
├── README.zh.md
├── LICENSE
├── demos/
│   └── donate/
│       ├── wechat-pay.jpg
│       └── alipay.jpg
└── skill/
    └── huoren-writer/
        ├── SKILL.md
        └── references/
            ├── style_rules.md
            └── examples.md
```

### 关键文件

| 文件 | 用途 |
| --- | --- |
| `skill/huoren-writer/SKILL.md` | 改写工作流和规则 |
| `skill/huoren-writer/references/style_rules.md` | 完整的禁用/鼓励表达清单 |
| `skill/huoren-writer/references/examples.md` | 改写前后对比范例 + 校准要点 |

---

## 支持项目

如果 huoren-writer 对你有帮助，欢迎请作者喝杯咖啡：

| 微信支付 | 支付宝 |
|:---:|:---:|
| <img src="demos/donate/wechat-pay.jpg" width="200"> | <img src="demos/donate/alipay.jpg" width="200"> |

## Star History

<p align="center">
  <a href="https://star-history.com/#quzhi-ai/huoren-writer&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=quzhi-ai/huoren-writer&type=Date&theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=quzhi-ai/huoren-writer&type=Date" />
      <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=quzhi-ai/huoren-writer&type=Date" width="600" />
    </picture>
  </a>
</p>

---

## License

MIT — see [LICENSE](LICENSE).

---

少一点打磨，多一点真的在想。

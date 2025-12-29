# 关于 KAPP-Restricted License (KAPP-R) v1.1

## 1. 协议初衷 (Our Philosophy)

**KAPP-R License** 是在 **MIT 协议** 基础上衍生出的“限制性宽松协议”。

在快应用（Quick App）生态中，由于部分设备厂商限制了用户卸载或禁用框架的权利，导致快应用具备了某种“不可摆脱性”。一些开发者利用这一特性，通过滥用支付接口、插入极高频率的广告、甚至通过诱导性链接进行套利，使快应用沦为“流氓软件”。

这种行为对**数字边缘人群**（如中老年用户、技术门槛较高的用户）造成了极大的困扰和财产风险。

**本协议的核心目标是：**
- **去商业化**：强制移除所有变现诱因，回归软件的工具属性。
- **保护弱势群体**：确保基于本协议的项目永远不会进化为侵扰性软件。
- **透明度**：切断任何隐性的利益链条。

---

## 2. 条款详细说明 (Clause Breakdown)

### 第一条：继承 MIT 的尊重
保留原作者的版权声明和许可声明。这是对开源精神的基本尊重。

### 第二条：功能性封杀 (核心修订项)
**不再仅仅限制 API 调用，而是限制“功能本身”。**
- **严禁支付**：衍生项目不得以任何手段（API、网页跳转、二维码图片）收钱、卖课、诱导打赏或开启订阅。
- **严禁广告**：严禁接入任何广告 SDK，严禁展示横幅、开屏、激励视频广告。
- **严禁变现导流**：禁止通过“套壳”网页等方式，在应用内变现。

### 第三条：第三方链接透明化 (新增项)
为了防止开发者通过“推荐链接”或“关联项目”获取隐形佣金（Affiliate Marketing）：
- **必须声明**：如果在应用内或代码仓库提供了第三方链接（如友链、推荐资源），必须同时放置一份声明，明确告知用户：**“本项目与该链接指向的对象不存在任何利益关系/分红关系。”**
- **文件形式**：建议在根目录创建 `LINK_STATEMENT.md` 进行集中公示。

### 第四条：自动终止条款
一旦衍生项目违反了第 2 条（开始加广告/收钱）或第 3 条（未公示利益关系），其获得的本授权将**立即自动失效**。

---

## 3. 为什么从 v1.0 升级到 v1.1？ (Revision Logic)

在 **v1.0** 版本中，我发现了一个逻辑漏洞：如果只限制调用 `quickapp.pay` 接口，恶意开发者依然可以展示一个“微信收款二维码”图片，或者通过 `webview` 跳转到一个带广告的网页。

**v1.1 的改进点：**
1. **从“代码层”提升到“行为层”**：只要你的程序最终实现了“收钱”或“展示广告”的效果，无论技术手段是什么，都属于违约。
2. **切断利益暗箱**：通过“利益无关声明”，防止项目被用作商业引流的“跳板”。
3. **强化不可撤销的清洁性**：让衍生版本必须保持和原版一样的纯净度。

---

## 4. 如何使用本协议？ (How to Apply)

如果你希望你的快应用项目被保护，请在项目根目录放置 `LICENSE` 文件，并将以下内容填充至顶部：

```text
KAPP-Restricted License (KAPP-R) Version 1.1
Copyright (c) <年份> <持有人姓名>
```

并在 `README.md` 中加入：
> **授权声明**：本项目采用 KAPP-R License v1.1 授权。除非用于纯粹非营利目的且不包含任何广告/支付功能，否则不得分发或修改本项目。

---

## 5. 常见问题 (FAQ)

**Q: 为什么不直接用 GPL 协议？**
A: GPL 强制开源代码，但不强制开发者不收钱。KAPP-R 允许你闭源（继承了 MIT 的宽松），但强制你**不准在快应用里通过广告和支付来骚扰用户**。

**Q: 如果我想加一个“买咖啡”的捐赠链接可以吗？**
A: 在基于本协议的**衍生作品**中是不允许的。本协议的目的是彻底斩断变现链条。如果你是原作者，你拥有解释权；但如果你是基于别人的 KAPP-R 项目进行修改，你严禁加入任何支付相关入口。

**Q: 第三方链接声明怎么写？**
A: 很简单。在你的“关于”页面或 README 里写：“本项目提供的所有外部链接均为技术交流使用，项目作者未从中获取任何经济利益。”

---

### 英文版摘要 (Summary for International Users)

**KAPP-R License v1.1** is a specialized license based on MIT, but with **hard restrictions** on monetization:
1. **No Monetization**: All forms of ads, payments, and donations are strictly forbidden in derivative works.
2. **Behavior-Based**: It bans the *result* (making money/showing ads), not just the *method* (APIs).
3. **Transparency Required**: Any external links must be accompanied by a "No Conflict of Interest" statement.
4. **Target**: Designed to protect users (especially the elderly) from intrusive "Quick App" software behaviors.

---
name: apple-us-gift-card
description: 在 apple.com 美区用招商银行万事达储蓄卡 + 国内账单地址购买 Apple 电子礼品卡（Gift Card by Email）的完整流程：不用美国地址、地址分段填法、35 字符限制、付款前检查、收码与美区兑换。
whenToUse: 用户要买或充值美区 Apple 礼品卡；不想找美国地址；结账页提示 Street Address 超过 35 个字符；礼品卡邮件迟迟未到；兑换提示代码无效或地区不符。
---

# 美区 Apple 礼品卡购买流程（招行万事达储蓄卡实测）

## 适用与前提

- 目标：给**美区 Apple ID** 充值，购买 `Apple Gift Card by Email`（电子卡，邮箱送达）。
- 实测卡种：**招商银行万事达（Mastercard）储蓄卡**。其他银行、其他卡种没有验证过，结果以实际为准。
- 区域锁定：美区卡只能兑换到美区 Apple ID；国区 ID 兑换会提示地区不符。

## 为什么不用美国地址

网上很多教程让你在账单地址里填美国地址。但卡是国内发的，账单地址却写美国，两边对不上。本流程的做法是：账单地址直接填**本人真实的国内地址**，把 `Country/Region` 改成 China。

## 关键事实（先记住这四条）

1. 美区结账页的 `Country/Region` **可以改成 China**。改成 China 后表单会变成中国地址格式（Province / City / District / Street / Apt），订单仍能下成功。
2. `Street Address` 上限 **35 个字符**（汉字、空格、标点都算 1 个），超了报 `Please enter a maximum of 35 characters.`
3. 地址必须**分段填**，绝对不要把「省 + 市 + 区 + 小区 + 楼栋」塞进街道栏。
4. 礼品卡邮件和订单确认邮件是**两封**：确认邮件来自 `your_order_US@orders.apple.com`；礼品卡邮件的发件人显示为下单时填的 From 名字，主题是 `Your Apple Gift Card`，很容易进垃圾邮件。

## 操作步骤

### 1. 选购

- apple.com 美区 → Apple Gift Card → 选 `Email` 送达 → 面额（第一次建议用小面额，如 Other Amount 填 $20）。
- 收件邮箱填能长期登录的邮箱（Gmail 最稳），兑换码就发到这里。
- 可以选 `Continue as Guest` 游客结账，不用登录 Apple 账号。

### 2. 账单地址（国内地址这么填）

`Country/Region` 选 **China**，然后：

| 字段 | 填法 | 示例（虚构） |
|---|---|---|
| Last Name | 姓的拼音 | `Zhang` |
| First Name | 名的拼音 | `San` |
| Province | 省，下拉选 | `Anhui` |
| City / Town | 市，拼音首字母大写 | `Hefei` |
| District (optional) | 区/县拼音 | `Baohequ` |
| Street Address | **只填路名 + 门牌号**，≤35 字符 | `moumoulu 123` |
| Apt, Suite, Bldg, Gate Code | 小区 / 楼栋 / 单元 / 室 / 门禁 | `5-2-1201` |

街道超限时按顺序处理：

1. 删掉省、市、区（它们已有独立字段）。
2. 小区名、楼栋、单元、室号挪到 Apt 栏。
3. 缩写：Road→Rd、Street→St、Avenue→Ave，去掉逗号和句号。
4. 仍超就只留「路名 + 门牌号」。

### 3. 付款前检查（招行万事达储蓄卡）

- 招商银行 App → 我的 → 银行卡 → 境外交易设置，确认境外交易 / 无卡支付已开启；不确定就打 95555 问「境外网上支付是否开通」。
- 卡内余额要够面额：储蓄卡是直接扣款，没有信用额度缓冲。
- 付款方式选 `Credit or Debit Card`，输入卡号支付。礼品卡订单在结账页通常显示 Apple Pay、PayPal 不可用（`not eligible for this payment method`）。

### 4. 下单后

- 先收到**订单确认邮件**，页面显示 `Your order has been placed`，订单状态页的进度条依次是 `Order Placed → Processing → Email Sent`。
- **礼品卡邮件**到账时间不固定，耐心等。主题 `Your Apple Gift Card`，发件人显示为你填的 From 名字。
- 找邮件：Gmail 搜 `subject:"Your Apple Gift Card"`，同时翻垃圾邮件和推广标签。

### 5. 兑换

- iPhone App Store → 右上角头像 → 兑换礼品卡或代码 → 手动输入。
- 必须已登录**美区 Apple ID**。
- 成功标志：账户余额增加对应金额。

## 排查表

| 现象 | 原因 | 处理 |
|---|---|---|
| Street Address 报 35 字符 | 地址没有分段 | 按上表拆分 |
| 付款被拒 / 订单取消 | 境外无卡支付未开、卡种不支持、风控 | 开境外支付；不要连续重试 |
| 迟迟没收到码 | 邮件进了垃圾箱 / 订单仍在处理 | 搜主题、查订单状态页；等了很久仍没有就联系 Apple 支持 |
| 兑换提示地区不符 | Apple ID 不是美区 | 切到美区 ID |
| 兑换提示已被使用 | 码泄露或已兑换 | 凭订单号联系 Apple 支持 |

## 风险与禁忌

- 必须用**本人真实账单地址**，不要编造或借用他人地址。
- 储蓄卡退款慢（7–30 天）且有汇差，失败重试前先查订单状态。
- 同一张卡不要连续下单，容易触发风控导致全部取消。
- 兑换码等同现金：不截图外发、不转发邮件、不输入到任何非 Apple 页面。
- 不要买「代充 / 代付」，黑卡来源会导致 Apple ID 被封。

## 已验证案例

2026-12，招商银行万事达储蓄卡，中国账单地址（拼音分段填写），$20 电子礼品卡，下单成功并收到礼品卡邮件。

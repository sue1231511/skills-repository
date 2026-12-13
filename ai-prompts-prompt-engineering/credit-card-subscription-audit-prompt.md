# credit-card-subscription-audit-prompt ｜ 信用卡订阅排查：把三个月账单丢给 AI 揪出自动续费和涨价

## 来源
- [X: @LinkWithMario](https://x.com/LinkWithMario/status/2128970264998281298)

## 功能描述
把三个月账单（先去掉卡号、姓名、地址）丢给 AI，揪出所有自动续费、涨价和试用转付费。完整提示词如下：

> Here are my last 3 months of bank and card statements. List every recurring charge in one table: merchant, amount, how often, first and last date seen, and the statement page. Flag price increases, duplicates (two plans doing the same job), and free trials that turned paid. Don't guess. If you can't tell whether a charge repeats, mark it UNSURE. Don't tell me what to cancel.

用法：从银行下载 3 个月账单（PDF 或 CSV），去掉账号、姓名和地址，上传给 ChatGPT、Claude、Gemini 或 Grok，贴上这段提示词。原帖提醒：逐行核对引用的页码；年付计划在 3 个月窗口里看不到，要扫 12 个月；Apple、Google、PayPal 一个名字下可能捆了多个订阅，要直接去这些账号里查；取消要自己去各商家账号页操作。

## 适合场景
- 定期清理信用卡、银行卡的自动续费和重复订阅
- 查涨价、试用转付费、同一功能买了两份

## 收录笔记
X 原帖已于 2026-12-05 直接打开核验，提示词全文与 2026-12-05 Grok 日报引文一致。来源为 2026-12-05 Grok 日报。（收录于 2026-12-05）

## 分类标签
`提示词` `生活` `订阅` `账单` `省钱` `英文提示词`

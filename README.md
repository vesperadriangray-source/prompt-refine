# prompt-refine

[简体中文](#简体中文) · [繁體中文](#繁體中文) · [English](#english)

```
/plugin marketplace add vesperadriangray-source/prompt-refine
/plugin install prompt-refine@prompt-refine
```

## 输出示例 / 輸出示例 / Example output

输入 / 輸入 / Input：

> 你是资深翻译。只参考公开页面，必要时登录账号查看。翻译要尽量准确，翻译要尽量准确，保持原文语气。

输出 / 輸出 / Output：

**✅ 已改**

| # | 原文 | 改为 | 原因 |
|---|---|---|---|
| 1 | 翻译要尽量准确，翻译要尽量准确 | 翻译要尽量准确 | 重复，删去一处 |

**待你决定**

1. ❓ “只参考公开页面”与“登录账号查看”字面冲突：
   - A. 只用公开页面
   - B. 公开页面优先，查不到时可登录
2. 💡 “尽量准确”无法核查，可改为“术语保留原文并括注译名”。

````
你是資深翻譯。只參考公開頁面，必要時登入帳號查看。翻譯要盡量準確，保持原文語氣。
````

---

## 简体中文

审改**你自己写的**提示词：找出用词不准、含义不清、字面冲突、冗余，最小改动，不加新意思，不擅改结构。

**适用**：system prompt、项目指令（CLAUDE.md 等）、skill、写给其他 AI 的指令。说“帮我改 / 优化 / 看看这个提示词”或贴出指令要求改进时触发。

**不适用**：想把短提示词扩写成长篇“完整版”、从零写新提示词。

**输出**：① 问题列表——“✅ 已改”表格 + “待你决定”（💡 建议加内容 / 改结构，❓ 需选读法 / 确认事实）；② 修改后的完整提示词（代码块，默认繁体，可指定语言）。

## 繁體中文

審改**你自己寫的**提示詞：找出用詞不準、含義不清、字面衝突、冗餘，最小改動，不加新意思，不擅改結構。

**適用**：system prompt、專案指令（CLAUDE.md 等）、skill、寫給其他 AI 的指令。說「幫我改 / 優化 / 看看這個提示詞」或貼出指令要求改進時觸發。

**不適用**：想把短提示詞擴寫成長篇「完整版」、從零寫新提示詞。

**輸出**：① 問題列表——「✅ 已改」表格 + 「待你決定」（💡 建議加內容 / 改結構，❓ 需選讀法 / 確認事實）；② 修改後的完整提示詞（程式碼區塊，預設繁體，可指定語言）。

## English

Reviews prompts **you wrote yourself**: fixes imprecise wording, ambiguity, literal conflicts and redundancy with minimal edits — no new meaning, no unrequested restructuring.

**Use for**: system prompts, project instructions (e.g. CLAUDE.md), skills, instructions for other AIs. Triggers on "refine / improve / check this prompt", or when you paste AI instructions and ask for improvements.

**Not for**: expanding a short prompt into a long "complete" one, or writing a prompt from scratch.

**Output**: ① an issue list — a "✅ Changed" table plus "For you to decide" (💡 suggested additions / restructuring, ❓ readings to choose / facts to confirm); ② the full revised prompt in a code block (Traditional Chinese by default; any language on request).

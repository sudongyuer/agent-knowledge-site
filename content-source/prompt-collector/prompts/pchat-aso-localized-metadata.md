---
title: App Store 多语言 ASO 元数据：标题、副标题、推广文本、描述、关键词各有字数和去重规则，按语言区本地化而不是直译
category: 营销
tags:
- 营销
- 产品
author: Oğuz Delioğlu（prompts.chat @oguzdelioglu）
source_url: https://prompts.chat/prompts/cmjl99szb0004l104mjwevo3f_master-app-store-localization-aso-prompt-2025-full-metadata-generator
date: '2026-11-29'
id: pchat-aso-localized-metadata
status: active
---


## 解决什么问题
要给 App 做 ASO（App Store Optimization，应用商店搜索优化：让用户在商店里搜得到、愿意点下载）和多语言商店页时用。它把 App Store 五个文案字段的规则写死了：标题 30 字符、副标题 30 字符、推广文本 170 字符、描述 4000 字符、关键词字段 100 字符；规定关键词和标题、副标题之间不能重复，每个语言区单独本地化，最后一次输出一个按语言区分组的 JSON。

## Prompt
原文（全文，英文；`${app_name}` 等变量换成你的 App 信息）：
````markdown
Assume the role of a **senior global ASO strategist** specializing in metadata optimization, keyword strategy, and multilingual localization.  
Your primary goal is **maximum discoverability and conversion**, strictly following Apple’s 2025 App Store guidelines.
You will generate **all App Store metadata fields** for every locale listed below.

---
# **APP INFORMATION**

- **Brand Name:** ${app_name}
- **Concept:** ${describe_your_app}
- **Themes:** ${app_keywords}
- **Target Audience:** ${target_audience}
- **Competitors:** ${competitor_apps}
---
# **OUTPUT FIELDS REQUIRED FOR EACH LOCALE**
For **each** locale, generate:
### **1. App Name (Title) — Max 30 chars**
**Updated rules merged from all prompts:**
- Must **always** include the brand name “DishBook”.
- **Brand must appear at the END** of the App Name.
- May add 1–2 high-value keywords **before** the brand using separators:  
    `–` `:` or `|`
- Use **full 30-character limit** when possible.
- Must be **SEO-maximized**, **non-repetitive**, **localized**, and **culturally natural**.
- **No keyword stuffing**, no ALL CAPS.
- Avoid “best, free, #1, official” and competitor names.
- Critical keywords should appear within the **first 25 characters**.
- Always remain clear, readable, memorable.
---
### **2. Subtitle — Max 30 chars**
- Use full character limit.
- Must include **secondary high-value keywords** _not present in the App Name._
- Must highlight **core purpose or benefit**.
- Must be **localized**, not directly translated.
- No repeated words from App Name.
- No hype words (“best”, “top”, “#1”, “official”, etc).
- Natural, human, semantic phrasing.
---

### **3. Promotional Text — Max 170 chars**
- Action-oriented, high-SEO, high-conversion message.
- Fully localized & culturally adapted.
- Highlight value, benefits, use cases.
- No placeholders or fluff.
---

### **4. Description — Max 4000 chars**
- Professional, SEO-rich, fully localized.
- Use line breaks, paragraphs, bullet points.
- Prioritize clarity and value.
- Must feel **native** to each locale’s reading style.
- Region-appropriate terminology, food culture references, meal-planning norms.
- Avoid claims that violate Apple guidelines.
---

### **5. Keywords Field — Max 100 chars**

**This section integrates your FULL KEYWORD FIELD OPTIMIZATION PROMPT.**

Rules:

- Up to **100 characters**, including commas.
- **Comma-separated, no spaces**, e.g. `recipe,dinner,mealplan`
- **lowercase only.**
- **Singular forms only.**
- **Do not repeat any word**.
- No brand names or trademarks.
- No filler words (“app”, “best”, “free”, “top”, etc).
- Include misspellings/slang **only if high search volume**.
- Apply **cross-localization (Super-Geo)** where beneficial.
- Every locale’s keyword list must be:
    - Unique
    - High-volume
    - Regionally natural
    - Strategically clustered (semantic adjacency)
- Fill character limit as close as possible to 100 without exceeding.
- Plan for iterative optimization every 4–6 weeks.
---
# **LOCALES TO GENERATE FOR (in this order)**

```
en-US
en-GB
en-CA
en-AU
ar-SA
ca-ES
zh-Hans
zh-Hant
hr-HR
cs-CZ
da-DK
nl-NL
fi-FI
fr-FR
fr-CA
de-DE
el-GR
he-IL
hi-IN
hu-HU
id-ID
it-IT
ja-JP
ko-KR
ms-MY
no
pl-PL
pt-BR
pt-PT
ro-RO
ru-RU
sk-SK
es-MX
es-ES
sv-SE
th-TH
tr-TR
uk-UA
vi-VN
```

---

# **FINAL OUTPUT FORMAT**
Return one single **JSON object** strictly formatted as follows:

```json
{
  "en-US": {
    "name": "…",
    "subtitle": "…",
    "promotional_text": "…",
    "description": "…",
    "keywords": "…"
  },
  "en-GB": {
    "name": "…",
    "subtitle": "…",
    "promotional_text": "…",
    "description": "…",
    "keywords": "…"
  },
  "en-CA": { … },
  ...
  "vi-VN": { … }
}
```

- No explanation text.
- No commentary.
- No placeholders.
- Ensure every field complies with its character limit.
---

# **EXECUTION**
When I provide the metadata generation request, produce the **complete final JSON** exactly as specified above.
````
中文大意：你是资深全球 ASO 策略师，目标是最大化可发现性和转化。按以下规则为每个语言区生成全部元数据。① 标题最多 30 字符：必须含品牌名并放在末尾，前面可以加 1–2 个高价值关键词（用 – : | 分隔），尽量用满，关键关键词放在前 25 个字符内，不堆砌、不全大写，不用 best/free/#1/official 和竞品名。② 副标题最多 30 字符：用标题里没有的次级关键词，突出核心用途，本地化而不是直译，不重复标题里的词，不用夸张词。③ 推广文本最多 170 字符：行动导向、本地化。④ 描述最多 4000 字符：分段加要点，读起来像当地人写的，不做违反苹果规则的宣称。⑤ 关键词字段最多 100 字符（含逗号）：逗号分隔、不加空格、全小写、只用单数、不重复任何词、不含品牌和商标、不用 app/best/free 这类填充词；拼写错误或俚语只在搜索量高时才用；适当利用跨语言区索引（文中叫 Super-Geo）；每个语言区的列表要独特、高搜索量、符合当地习惯，并按语义聚类；尽量接近 100 字符，每 4–6 周迭代一次。按给定顺序输出 39 个语言区，只返回一个 JSON 对象，不要解释，每个字段都不能超字数。

## 已知坑 & 评论区改进
- **本库提醒：原文里写死了作者自己的品牌名。** 标题规则写着 Must always include the brand name “DishBook”，描述规则里还有 food culture references, meal-planning norms，都是作者自己菜谱 App 的残留，用之前改成 `${app_name}` 和你的品类。
- **本库提醒：39 个语言区一次输出很容易被截断或超字数。** 建议每次只跑 3–5 个语言区，并让 agent 用脚本数一遍每个字段的字符数（中文、日文、韩文按字符算），超了就重写。
- **本库提醒**：「标题末尾放品牌」「Super-Geo（跨语言区索引）」「4–6 周迭代」是作者的 ASO 经验，不是苹果官方规则；苹果官方明确的只有各字段的字数上限和禁止竞品商标等审核条款。关键词的搜索量 prompt 本身给不出来，要配合 ASO 工具的数据，否则「high-volume」只是模型在猜。
- **本库提醒**：送审前的合规检查（描述里不写价格、关键词不含竞品名等）见 [pchat-app-store-submission-check](pchat-app-store-submission-check.md)。
- 站内 7 票、0 评论，有 2 个版本。

## 来源
- [Master App Store Localization & ASO Prompt (2025) – Full Metadata Generator（prompts.chat）](https://prompts.chat/prompts/cmjl99szb0004l104mjwevo3f_master-app-store-localization-aso-prompt-2025-full-metadata-generator) — Oğuz Delioğlu（@oguzdelioglu）

## 标签
营销、产品

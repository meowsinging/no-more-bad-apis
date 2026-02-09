# no-more-bad-apis 🚫🤖

> **A strict Agent Skill that empowers AI to produce Engineer-Ready API specs via Vibe Coding.**

---

## 🇺🇸 English Version

### 😩 The Pain

#### 🫠 For Muggles
*I'm just afraid of being scolded by devs.*
When Vibe Coding, your biggest fears are:
1.  **"Accidental Technical Debt"**: Lack of tech knowledge leads to messy naming and architectural holes. It works, but it's a "maintenance nightmare".
2.  **"Looking Like an Outsider"**: You want AI-generated specs to look like they were written by a Senior Engineer at Google.
3.  **"The Review Panic"**: You want engineers to say "This looks professional!" instead of "Who wrote this trash?".

#### 🤯 For Engineers
*We are tired of cleaning up after AI (and humans).*
1.  **「RESTful Native」**: Turn verbal requests into precise REST verbs.
2.  **"RPC Style PTSD"**: Seeing `POST /deleteUser` causes physical pain. We need strict REST Level 2.
3.  **"Stop Being a Code Cop"**: Put the rules in the Skill and let the AI review itself.

`no-more-bad-apis` is your **"Enterprise-Grade Camouflage Kit"**. It enforces hardcore API rules in the background, upgrading your Vibe into high-end, **RESTful Level 2** specifications.

---

### 📂 Structure
```text
no-more-bad-apis/
├── system_prompt.md       # [The Soul] Strict enforcement logic for AI
└── README.md
```

`no-more-bad-apis` focuses on transforming business vibes into high-quality RESTful designs, ensuring your API endpoints and status codes are enterprise-ready.

---

### 🚀 How to Use (IDE / File Context Mode)

**Step 1: Installation & Deployment**

Choose one of the following methods:
* **Manual Deployment**: Directly place the `no-more-bad-apis` folder into your IDE's AI skill directory (e.g., `.agent/skills`).
* **Automated Prompt**: If you're unsure where to put it, paste this prompt to the AI:

```markdown
# Instruction: Automated Skill Installation

Please:
1. **Detect Environment**: Identify the standard path for AI Skills/Agents in this IDE (e.g., `.agent/skills`).
2. **Deploy Folder**: Move/Create the `no-more-bad-apis` folder in that path.
3. **Verify Structure**: Ensure core logic files are included.
```

**Step 2: Activate Governance**
Once installed, use this prompt:

```markdown
# Instruction: Activate "no-more-bad-apis" Governance

Activate API Governance Mode based on the installed skill.
```

---

### Example Output
- `POST /students` (Correct)
- `PATCH /students/{id}/seat` (Correct - RESTful)
- **Body Example:**
```json
{
  "student_id": "s99001",
  "class_name": "3-A",
  "seat_number": 25,
  "math_score": 95.5
}
```

================================================================================

## 🇹🇼 中文版本

### 😩 痛點 (The Pain)

#### 🫠 For Muggles (麻瓜版)
*啊我就怕被罵啊*
作為一個**專業麻瓜**，我們在玩 **Vibe Coding** 的時候最大的恐懼：
1.  **「就怕 Vibe 出一堆技術債」**：擔心 AI 噴出來的架構漏洞百出、命名髒亂，導致產出物變成「難以維護的混亂現場」。
2.  **「別讓人看出我是外行」**：我不懂什麼 RESTful，但我希望規格看起來就像資深工程師寫的一樣專業。
3.  **「專業工程師也說讚」**：讓接手的工程師驚訝地問：「這 API 規範寫得這麼標準，你真的不是本科生嗎？」

#### 🤯 For Engineers (工程師版)
*我們受夠了幫 AI (和人類) 收爛攤子。*
1.  **「RESTful 原生化」**：將口語請求精準轉換為 REST 動詞。
2.  **「RPC 風格的 PTSD」**：看到 `POST /deleteUser` 會引發生理不適。我們需要強制的 REST Level 2 執法。
3.  **「懶得當 Code Review 警察」**：把規範寫進 Skill，讓 AI 把髒東西擋在 Commit 之前。

`no-more-bad-apis` 就是你的 **「企業級偽裝套件」**。它在後台強制執行硬核規矩，讓你的 Vibe 直接升級為符合 **企業級 (RESTful Level 2)** 標準的高級感 API 規格。

---

###  檔案結構 (Structure)
```text
no-more-bad-apis/
├── system_prompt.md       # 【核心靈魂】直接餵給 AI 的執法邏輯
└── README.md
```

`no-more-bad-apis` 專注於將您的業務邏輯轉換為高品質的 RESTful 設計，確保 API 端點與狀態碼完全符合行業標準。

---

### 🚀 如何使用 (IDE / File Context Mode)

**第一步：安裝與部署**

您可以選擇以下其中之一：
* **手動部署**：直接將 `no-more-bad-apis` 資料夾放到 IDE 調用的 Skill 資料夾中（例如 `.agent/skills`）。
* **自動指令**：如果不確定路徑的話，可以貼上這段 Prompt 給 AI：

```markdown
# 指令：自動化安裝 AI Skill

請執行以下步驟：
1. **偵測環境**：識別目前 IDE 的 AI Skill/Agent 存放路徑（如 `.agent/skills`）。
2. **部署檔案**：將 `no-more-bad-apis` 資料夾部署至該路徑。
3. **確認結構**：確保目錄包含執法核心檔案。
```

**第二步：啟動治理**
安裝完成後，貼上此指令啟動：

```markdown
# 指令：啟動 "no-more-bad-apis" 治理

請啟動 API 治理模式，並嚴格遵守該 Skill 內定義的 REST Level 2 規則。
```

---

### 範例產出
- `POST /students` (正確)
- `PATCH /students/{id}/seat` (正確 - RESTful)
- **JSON Body 範例：**
```json
{
  "student_id": "s99001",
  "class_name": "3-A",
  "seat_number": 25,
  "math_score": 95.5
}
```

---
*Made with ❤️ (and a lot of frustration towards bad APIs)*
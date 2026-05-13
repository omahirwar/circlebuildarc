# Arc Build 

# Circle Entity Secret Setup Guide 🚀

A beginner-friendly guide to generate and register a Circle Entity Secret using Node.js and TypeScript.

---

# 📦 Requirements

Before starting, make sure you have:

- Node.js (v18+ recommended)
- npm installed
- VS Code (or any code editor)
- A Circle account
- Circle API Key

Create account:

https://console.circle.com

---

# 📁 Create Project

Open PowerShell or Terminal:

```bash
mkdir circle-entity-secret-guide
cd circle-entity-secret-guide
```

---

# ⚙️ Initialize Node Project

```bash
npm init -y
```

---

# 📥 Install Dependencies

```bash
npm install @circle-fin/developer-controlled-wallets dotenv
```

Install TypeScript tools:

```bash
npm install -D tsx typescript
```

---

# 📂 Project Structure

```text
circle-entity-secret-guide/
│
├── .env
├── 1.ts
├── 2.ts
├── package.json
└── node_modules/
```

---

# 🔐 Step 1 — Generate Entity Secret

Create file:

```powershell
notepad 1.ts
```

Paste this code:

```ts
import { generateEntitySecret } from "@circle-fin/developer-controlled-wallets";

const result = generateEntitySecret();

console.log("Generated Entity Secret:");
console.log(result);
```

Save file.

---

# ▶️ Run Script

```bash
npx tsx 1.ts
```

Example output:

```bash
Generated Entity Secret:
xxxxxxxxxxxxxxxxxxxxxxxx
```

Copy the generated secret.

---

# 🔑 Step 2 — Create `.env`

Create `.env` file:

```powershell
notepad .env
```

Paste:

```env
CIRCLE_API_KEY=YOUR_API_KEY
CIRCLE_ENTITY_SECRET=YOUR_GENERATED_SECRET
```

Example:

```env
CIRCLE_API_KEY=TEST_API_KEY:xxxxxxxxxxxxxxxx
CIRCLE_ENTITY_SECRET=xxxxxxxxxxxxxxxx
```

⚠️ Important:
- No quotes
- No spaces around `=`
- Save file using `Ctrl + S`

---

# 🔒 Step 3 — Register Entity Secret

Create file:

```powershell
notepad 2.ts
```

Paste this code:

```ts
import dotenv from "dotenv";
dotenv.config();

import fs from "fs";

import {
  registerEntitySecretCiphertext,
} from "@circle-fin/developer-controlled-wallets";

(async function main() {
  const apiKey = process.env.CIRCLE_API_KEY;
  const entitySecret = process.env.CIRCLE_ENTITY_SECRET;

  if (!apiKey || !entitySecret) {
    throw new Error(
      "Missing CIRCLE_API_KEY or CIRCLE_ENTITY_SECRET in .env"
    );
  }

  const response = await registerEntitySecretCiphertext({
    apiKey,
    entitySecret,
    recoveryFileDownloadPath: "./",
  });

  fs.writeFileSync(
    "recovery_file_data",
    response.data?.recoveryFile ?? ""
  );

  console.log("Entity secret registered successfully");
  console.log("Recovery file saved: recovery_file_data");
})();
```

Save file.

---

# ▶️ Run Registration

```bash
npx tsx 2.ts
```

Expected output:

```bash
Entity secret registered successfully
Recovery file saved: recovery_file_data
```

---

# ✅ Final Project Structure

```text
circle-entity-secret-guide/
│
├── .env
├── 1.ts
├── 2.ts
├── recovery_file_data
├── package.json
├── package-lock.json
└── node_modules/
```

---

# ❌ Common Errors & Fixes

## 1. Empty `1.ts` or `2.ts`

Problem:

```bash
npx tsx 1.ts
```

No output.

Fix:
- Add code properly
- Save file using `Ctrl + S`

---

## 2. `.env` Not Working

Wrong:

```env
CIRCLE_API_KEY = value
```

Correct:

```env
CIRCLE_API_KEY=value
```

---

## 3. Missing API Key Error

Get your API Key from:

https://console.circle.com

---

## 4. Wrong Folder

Check current folder:

```bash
pwd
```

Should show:

```text
circle-entity-secret-guide
```

---

# 🎉 Done

You successfully:
- Generated Entity Secret
- Registered Entity Secret
- Created Recovery File
- Configured Circle Developer Controlled Wallets

---

# 📚 Useful Links

- https://developers.circle.com
- https://developers.circle.com/w3s/docs/developer-controlled-wallets-sdk
- https://github.com/circlefin

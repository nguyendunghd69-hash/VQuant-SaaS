<h1 align="center">🛡️ VQuant Capital — Trading Discipline SaaS</h1>

<p align="center">
  <strong>Cloud Risk Rules · Violation Log · MetaTrader 5 Enforcement</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js%2014-000000?style=for-the-badge&logo=next.js&logoColor=white"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Status--In%20Development-FF6D00?style=for-the-badge"/>
</p>

---

## 📖 Overview

**VQuant Capital** is a team SaaS project that turns trading discipline rules into server-side enforcement: traders set limits on the web and an engine checks their MetaTrader 5 account against them.

### 🎯 What It Does

1. ⚙️ **Configures** lot, TP/SL and trailing limits per symbol
2. 📉 **Caps** daily trades and daily loss
3. 🔎 **Monitors** the account with a Python engine
4. 🧾 **Records** every violation
5. 💳 **Models** orders and licenses for subscriptions

---

## 🏗️ System Architecture

```
┌──────────────┐    ┌──────────────────────┐    ┌──────────────┐
│  Next.js UI  │───▶│  API routes + Prisma │◀───│ Python engine│◀── MT5
│  Dashboard   │    │  Config / Violations │    │ Enforcer     │
└──────────────┘    └──────────────────────┘    └──────────────┘
```

---

## ✨ Key Features

### 🛡️ Discipline
| Feature | Description |
|---------|-------------|
| **Rules** | XAUUSD and US30 limits |
| **Daily limits** | Maximum trades and maximum loss |
| **Violation log** | History with violation type |
| **Simulation mode** | Engine runs without an MT5 terminal |

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Frontend** | Next.js 14, React, Tailwind CSS |
| **Backend** | Next.js API routes, Prisma |
| **Engine** | Python, MetaTrader5 package |

---

## 📂 Project Structure

```
src/app/            # dashboard and API routes
prisma/             # data model
python_engine/      # discipline enforcer
```

---

## ⚠️ Disclaimer

> This is a **showcase repository**. Source code is not included.  
> Team project, published with permission. My role: front-end development. The product is still in development.

---

## 📄 License

All rights reserved.

---

<p align="center">
  <strong>Nguyễn Mạnh Dũng</strong>
  <br/>
  <a href="https://github.com/nguyendunghd69-hash">github.com/nguyendunghd69-hash</a>
</p>

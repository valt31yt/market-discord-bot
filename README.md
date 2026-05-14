# 🛒 Roblox Asset Market Bot

A Discord bot to manage your Roblox asset marketplace with full ticket system, Roblox account verification, and automatic game-pass ownership checking.

---

## ✨ Features

| Command | Who | Description |
|---------|-----|-------------|
| `/verify <username>` | Everyone | Link a Discord account to a Roblox account via profile-description code |
| `/unlink <user>` | Admin | Remove a Discord ↔ Roblox link |
| `/shoppanel` | Admin | Post the interactive shop embed in the current channel |
| `/addproduct` | Admin | Add a product (name, description, pass link, file) to the shop |

### Purchase flow
1. User clicks **Open a Ticket** → selects a product from the dropdown
2. Bot creates a **private ticket channel** (user + admins only)
3. Bot sends the game-pass link + an **"I bought it"** button
4. User buys the pass on Roblox, comes back, clicks the button
5. Bot shows **"Verification Pending"** and calls the Roblox Inventory API
6. ✅ If the pass is found → bot sends the product file directly in the ticket channel
7. ❌ If not found → bot asks the user to make their inventory public and retry

---

## 🚀 Setup

### 1. Prerequisites
- Node.js **v18+**
- A Discord application & bot token — [Discord Developer Portal](https://discord.com/developers/applications)

### 2. Install dependencies
```bash
npm install
```

### 3. Configure environment variables
```bash
cp .env.example .env
```

Edit `.env` with your values:

| Variable | Description |
|----------|-------------|
| `DISCORD_TOKEN` | Your bot token |
| `CLIENT_ID` | Your application's client ID |
| `GUILD_ID` | Your server's ID |
| `ADMIN_ROLE_ID` | Role ID that grants admin access to the bot |
| `TICKET_CATEGORY_ID` | (Optional) Category ID where ticket channels are created |
| `VERIFY_CODE_TTL` | Minutes before a verification code expires (default: 15) |

### 4. Register slash commands
```bash
npm run deploy
```

### 5. Start the bot
```bash
npm start
```

---

## 📁 Project structure

```
roblox-market-bot/
├── src/
│   ├── commands/
│   │   ├── verify.js         # /verify
│   │   ├── unlink.js         # /unlink
│   │   ├── shoppanel.js      # /shoppanel
│   │   └── addproduct.js     # /addproduct
│   ├── events/
│   │   ├── ready.js
│   │   └── interactionCreate.js
│   ├── handlers/
│   │   ├── verifyHandler.js  # Verify button logic
│   │   └── shopHandler.js    # Ticket & purchase flow
│   ├── database.js           # SQLite (better-sqlite3)
│   ├── roblox.js             # Roblox API helpers
│   └── index.js              # Entry point
├── data/                     # Auto-created — SQLite DB lives here
├── products/                 # Auto-created — uploaded product files stored here
├── deploy-commands.js        # Registers slash commands
├── package.json
└── .env.example
```

---

## ⚠️ Notes

- **Roblox inventory privacy** — The ownership check (`/v1/users/{id}/items/GamePass/{passId}`) only works when the buyer's inventory is **public**. Buyers will be reminded of this if verification fails.
- **File size limit** — Discord attachments are limited to **25 MB** (free) / **500 MB** (Nitro). Keep product files below 25 MB.
- **Persistence** — All data (users, products, tickets) is stored in `data/market.db` (SQLite). Back it up regularly.

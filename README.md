# ⚡ QuantBot Backend — Binance Trading Server

Backend Node.js qui reçoit les signaux du bot frontend et exécute les ordres sur Binance.

---

## 🚀 Déploiement en 5 minutes (Railway — recommandé)

### Étape 1 — Créer vos clés API Binance

1. Ouvrez l'app **Binance** sur votre téléphone
2. Menu → **Profil** → **Gestion des API** → **Créer une API**
3. Choisissez **"Clé générée par le système"**
4. Activez uniquement **"Trading au comptant"** (désactivez les retraits !)
5. Notez la **clé API** et le **secret** (visible une seule fois)

> ⚠️ Pour tester sans risque, activez d'abord `USE_TESTNET=true` et créez des clés sur https://testnet.binance.vision/

---

### Étape 2 — Déployer sur Railway

1. Créez un compte sur [railway.app](https://railway.app) (gratuit)
2. **New Project** → **Deploy from GitHub repo**
3. Uploadez ce dossier (ou connectez votre GitHub)
4. Dans **Variables** de votre service Railway, ajoutez :

```
BINANCE_API_KEY=votre_cle_ici
BINANCE_SECRET_KEY=votre_secret_ici
BOT_SECRET_KEY=un_mot_de_passe_secret_fort_32_chars
USE_TESTNET=true
TRADE_ALLOCATION=0.05
MAX_CAPITAL_EXPOSURE=0.30
STOP_LOSS_PCT=0.03
TAKE_PROFIT_PCT=0.06
ALLOWED_PAIRS=BTCUSDT,ETHUSDT,BNBUSDT
```

5. Railway déploie automatiquement — récupérez l'**URL publique** (ex: `https://quantbot-prod.up.railway.app`)

---

### Étape 3 — Alternative : Render (aussi gratuit)

1. [render.com](https://render.com) → **New Web Service**
2. Connectez votre repo GitHub
3. Build Command : `npm install`
4. Start Command : `node src/server.js`
5. Ajoutez les variables d'environnement identiques à Railway

---

### Étape 4 — Connecter le bot frontend

Dans le bot QuantBot (artifact), ajoutez en haut du fichier :

```javascript
const BACKEND_URL = "https://votre-url.up.railway.app";
const BOT_SECRET  = "votre_BOT_SECRET_KEY";
```

Puis modifiez la fonction `executeTrade()` dans le bot :

```javascript
async function executeTrade(symbol, action, signal, price) {
  const response = await fetch(`${BACKEND_URL}/api/order`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-bot-secret": BOT_SECRET,
    },
    body: JSON.stringify({ symbol, action, signal, price }),
  });
  return response.json();
}
```

---

## 📡 API — Toutes les routes

### `GET /health` — Santé du serveur (public)
```
https://votre-url/health
→ { "status": "ok", "mode": "TESTNET", "uptime": 3600 }
```

### `GET /api/status` — Statut complet
```
Headers: x-bot-secret: votre_clé
→ balances, positions ouvertes, stats P&L, config
```

### `POST /api/order` — Envoyer un signal
```json
{
  "symbol": "BTCUSDT",
  "action": "BUY",
  "signal": "RSI_OVERSOLD + MA_CROSS",
  "price": 67800
}
```

### `GET /api/positions` — Positions ouvertes
### `GET /api/history?limit=50` — Historique des trades
### `DELETE /api/positions/BTCUSDT` — Fermer position manuellement

---

## 🛡️ Gestion du risque intégrée

| Paramètre | Défaut | Description |
|---|---|---|
| `TRADE_ALLOCATION` | 5% | % du capital par trade |
| `MAX_CAPITAL_EXPOSURE` | 30% | % max engagé simultanément |
| `STOP_LOSS_PCT` | 3% | Stop-loss automatique |
| `TAKE_PROFIT_PCT` | 6% | Take-profit automatique |

Le cron vérifie les SL/TP **toutes les 30 secondes** automatiquement.

---

## 🧪 Test local

```bash
# 1. Installation
npm install

# 2. Copier et remplir le .env
cp .env.example .env
nano .env

# 3. Test connexion Binance
npm test

# 4. Démarrer en développement
npm run dev

# 5. Tester l'API
curl http://localhost:3000/health
curl -H "x-bot-secret: votre_clé" http://localhost:3000/api/status
```

---

## ⚠️ Avertissement

Ce logiciel est fourni à titre éducatif. Le trading de cryptomonnaies comporte des risques importants de perte en capital. Testez toujours en mode TESTNET avant d'utiliser du capital réel. L'auteur décline toute responsabilité pour les pertes financières.

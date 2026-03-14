# AvtoBozor — Telegram Mini App
## Car Parts Marketplace for Tashkent

---

## 🚀 How to Deploy (Step by Step)

### Step 1 — Host the file
Upload `index.html` to one of these:
- **Vercel** (free): `vercel deploy` → get HTTPS URL
- **Netlify** (free): drag-drop `index.html` → get HTTPS URL
- **GitHub Pages** (free): push to repo → enable Pages

> ⚠️ Telegram requires HTTPS. localhost won't work.

### Step 2 — Create your Telegram Bot
1. Open [@BotFather](https://t.me/BotFather)
2. Send `/newbot` → name it e.g. `AvtoBozor_bot`
3. Copy the **API token**

### Step 3 — Configure Mini App in BotFather
1. Send `/newapp` to BotFather
2. Select your bot
3. Paste your HTTPS URL
4. BotFather gives you a link like `t.me/YourBot/app`

### Step 4 — Handle Orders (Backend)
When user clicks "Оформить заказ", the app calls:
```js
tg.sendData(JSON.stringify({ action:'checkout', items:[...], total:... }))
```
Your bot receives this via the `web_app_data` update.

Simple Python handler:
```python
@bot.message_handler(content_types=['web_app_data'])
def handle_order(message):
    data = json.loads(message.web_app_data.data)
    bot.send_message(ADMIN_ID, f"New order! Total: {data['total']}")
```

---

## 📦 Products Included (10 most sold in Tashkent)

| # | Product | Brand | Price |
|---|---------|-------|-------|
| 1 | Масляный фильтр W712/83 | MANN-FILTER | 38,000 |
| 2 | Воздушный фильтр LX1766 | MAHLE | 45,000 |
| 3 | Тормозные колодки (передние) | REMSA | 95,000 |
| 4 | Свечи зажигания BKR6E (4шт) | NGK | 68,000 |
| 5 | Комплект ГРМ (ремень + ролики) | GATES | 185,000 |
| 6 | Амортизатор передний | SACHS | 210,000 |
| 7 | Аккумулятор Blue Dynamic 60Ah | VARTA | 680,000 |
| 8 | Комплект сцепления | VALEO | 420,000 |
| 9 | Лампа H4 12V 100/90W (2шт) | BOSCH | 42,000 |
| 10 | Моторное масло 5W-30 4л | MOBIL 1 | 147,000 |

Compatible with: Chevrolet Cobalt, Nexia 3, Lacetti, Gentra, Daewoo Damas, Matiz

---

## 🔧 Adding Real Product Photos

In `index.html`, find the `PRODUCTS` array. Each product has an `images` array:
```js
images: [
  'https://your-cdn.com/photo1.jpg',  // main photo
  'https://your-cdn.com/photo2.jpg',  // detail view
  'https://your-cdn.com/photo3.jpg',  // packaging
]
```
Replace with real photos from your inventory.

---

## 💳 Payment Integration Options (Uzbekistan)
- **Payme**: `https://checkout.paycom.uz`
- **Click**: `https://my.click.uz/services/pay`
- **Uzcard**: contact bank directly for e-commerce API

---

## 📲 Next Steps (Revenue Path)
1. Find 1 auto parts seller at Farhad Bozor
2. Offer to run their Telegram channel + mini app for 10-15% commission
3. Start with 10 products, scale up
4. Total addressable market: Tashkent has ~2M registered cars

# La Mia Vita — italyan restorani sayti

Samarqanddagi **La Mia Vita** italyan restorani uchun bir sahifali (single-page) veb-sayt.
O'zbek tilida (ru/en tarjimalar ham mavjud), to'liq responsive — telefon, planshet va kompyuterda bir xil yaxshi ko'rinadi.

## Loyiha tuzilishi

```
index.html            — saytning o'zi (CSS va JS inline)
server.js             — lokal ko'rish uchun oddiy statik server (port 8123)
vercel.json           — Vercel deploy sozlamalari (CSP headerlari bilan)
robots.txt            — qidiruv tizimlari uchun
```

Rasmlar mavjud bo'lmagani uchun sayt rasmga bog'liq emas — taom kartochkalari va
hero/interyer uchun stilizatsiya qilingan placeholderlar ishlatilgan (soxta src yaratilmagan).

## Lokal ishga tushirish

```bash
node server.js
# brauzerda: http://localhost:8123
```

## Barcha ma'lumotlar qayerda?

Saytdagi barcha ma'lumotlar `index.html` ichidagi **`CONFIG`** obyektida:

| Nima | Qayerda |
|---|---|
| Telefon, manzil, ish vaqti | `CONFIG.phone`, `CONFIG.address`, `CONFIG.hours` |
| Reyting va sharhlar soni | `CONFIG.rating` (4.2), `CONFIG.reviewsCount` (17) |
| Menyu (nom, narx, kategoriya) | `CONFIG.menuFallback` |
| Sharhlar | `CONFIG.reviews` |
| Instagram havolasi | `CONFIG.instagram` |
| To'liq e-menu havolasi | `CONFIG.menuUrl` |
| Google Sheet (keyin ulanadi) | `CONFIG.menuSheetId` |

### Yangi taom qo'shish / o'zgartirish

`CONFIG.menuFallback` ga qator qo'shing:

```js
{ name: "Блюдо", nameUz: "Taom nomi", price: "100 000 so'm", category: "Kategoriya nomi" }
```

- **`name`** — e-menu'dagi asl (ruscha) nom.
- **`nameUz`** — saytda ko'rsatiladigan o'zbekcha nom.
- **`price`** — narx, so'mda.
- **`category`** — kategoriya nomi; u `CATEGORIES` ro'yxatida bo'lishi kerak.

> Narxlar restoranning rasmiy e-menu ma'lumotlaridan olingan va tasdiqlangan.
> Uydirma taom, narx yoki tavsif qo'shilmagan.

### Google Sheet ulash

`CONFIG.menuSheetId` hozircha `"SHEET_ID_shu_yerga"` holatida — Google Sheet keyinroq
ulanadi. Sheet ulangach, menyu ma'lumotlari Sheet'dan o'qiladi, `menuFallback` esa
faqat Sheet ishlamagan holatda fallback sifatida ishlaydi (mavjud integratsiya saqlanadi).

## Sayt jonli (GitHub Pages)

Sayt **GitHub Pages**'da ishga tushirilgan:

👉 **https://ztech-com.github.io/La-Mia-Vita/**

Har safar `git push` qilganingizda sayt avtomatik yangilanadi.

## Vercel'ga deploy (bepul, muqobil)

1. Loyihani GitHub'ga yuklang (repo yarating → `git push`).
2. [vercel.com](https://vercel.com) ga kiring → **Add New Project** → GitHub reponi tanlang.
3. **Framework Preset**: "Other" (yoki "Static HTML") — boshqa hech narsa o'zgartirmang → **Deploy**.
4. Bir daqiqada tayyor: `https://loyiha-nomi.vercel.app` URL beriladi.

### Deploydan so'ng

- Telefon, manzil va ish vaqtini tekshiring: `CONFIG` → `phone`, `address`, `hours`.
- `CONFIG.menuSheetId` ni haqiqiy Google Sheet ID bilan almashtiring.
- Xohlasangiz `CONFIG.telegram` ga Telegram havolangizni qo'shing — tugma avtomatik chiqadi.

## Tayyorlik holati

| Narsa | Holat |
|---|---|
| Telefon, manzil, ish vaqti (09:00–23:30) | ✅ to'ldirilgan |
| Menyu (tasdiqlangan narxlar bilan) | ✅ to'ldirilgan |
| Sharhlar, reyting (4.2 · 17) | ✅ to'ldirilgan |
| Google Maps xaritasi | ✅ ishlaydi |
| Favicon | ✅ inline SVG |
| `CONFIG.menuSheetId` | ⏳ Google Sheet keyin ulanadi (ixtiyoriy) |
| `og:image` | ⏳ rasm tayyor bo'lgach qo'shiladi (ixtiyoriy) |

## Tekshirish

```bash
npm test   # server.js sintaksisini tekshiradi
```

## Xavfsizlik

Sayt quyidagi xavfsizlik choralari bilan himoyalangan:

- **Content-Security-Policy (CSP)** — `vercel.json` va `server.js` da sozlangan
  (tashqi skriptlarni bloklaydi, Google Fonts va xarita iframe'iga ruxsat beradi).
- **HSTS** — `Strict-Transport-Security` headeri, HTTPS majburiy (Vercel).
- **X-Frame-Options / X-Content-Type-Options / Referrer-Policy / Permissions-Policy** headerlari.
- **Path traversal himoyasi** — `server.js` faqat loyiha papkasidagi fayllarni
  ko'rsatadi, noto'g'ri URL'lar (masalan `%zz`) serverni qulatmaydi.
- **Maxfiy kalitlar** — `.env` fayllari `.gitignore` da, repo'ga tushmaydi.

Yangi tashqi resurs (skript, font, iframe) qo'shsangiz — CSP'ni ham yangilang,
aks holda u bloklanadi.

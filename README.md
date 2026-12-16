# Ali Web Designer — Website + Server Code

Ye poori website hai **server code ke saath**. Is mein sab kuch hai:
premium black-gold design, 10 website types prices ke saath, animated
preview, "Order Place Karo" button, orders server par save, WhatsApp
button, aur chhupa hua admin login jahan se sab kuch badal sakte ho.

## Files kya hain

- `server.js` — server ka code (orders save, admin login, sab kaam)
- `public/index.html` — website ka page (design + admin panel)
- `data.json` — database (prices, WhatsApp number, orders yahan save hote hain)
- `package.json` — server chalane ki maloomat
- `public/uploads/` — admin se upload ki hui pictures/videos yahan aati hain

## Apne computer par chalana (test karne ke liye)

1. Pehle Node.js install karo: https://nodejs.org (LTS wala)
2. Is folder mein terminal / command prompt kholo
3. Ye do command chalao:

   ```
   npm install
   npm start
   ```

4. Browser mein kholo: http://localhost:3000

## Website LIVE karna (internet par)

### Asaan tareeqa — Render (free shuru ho sakta hai)

1. https://render.com par account banao
2. Ye code GitHub par upload karo (github.com par naya repository bana kar)
3. Render mein "New → Web Service" dabao, apna GitHub repository choose karo
4. Settings ye rakho:
   - Build Command: `npm install`
   - Start Command: `npm start`
5. "Deploy" dabao. Thodi dair mein tumhari website ka link mil jayega.

**Ek zaroori baat:** Render ke free plan par server restart hone se
`data.json` purani halat par wapas ja sakta hai (orders/prices reset).
Hamesha ke liye safe rakhna hai to Render ka paid plan + "Persistent Disk"
lagao, ya VPS lo (neeche dekho). Railway (railway.app) bhi isi tarah
chalta hai, wahan "Volume" lagane se data safe rehta hai.

### VPS par (sab se pakka tareeqa)

1. Koi sasta VPS lo (Hostinger, Contabo waghera), Ubuntu wala
2. VPS mein Node.js install karo, ye folder upload karo
3. `npm install` phir `npm start` — website chal jayegi
4. Hamesha chalti rahe is ke liye: `npm install -g pm2` phir
   `pm2 start server.js` — server band bhi ho to khud chal jayega

## Admin login kahan hai? (chhupa hua)

Website ke **sab se neeche footer mein "Ali Web Designer" naam par tap**
karo — login khul jayega. Koi admin button nazar nahi aata, sirf tumhe
pata hai.

**Pehli dafa login:** jo password likhoge, wahi tumhara admin password
ban jayega. Acha sa password rakho aur yaad rakhna — bhool gaye to
`data.json` mein `"admin"` ke andar `salt` aur `hash` ko `null` kar do,
phir naya password bana sakte ho.

## Admin panel mein kya hota hai

- Upar chhota sa **💾 Save Karo** button hamesha nazar aata hai.
  Jo bhi badlo (WhatsApp number, price, picture, video, likhai) —
  upar aa kar Save Karo daba do, sab save ho jayega.
- **Orders:** saare orders yahan aate hain. Status badlo
  (Naya / Ban Raha Hai / Mil Gaya), customer ko seedha WhatsApp karo.
- **Settings:** apna WhatsApp number, website ka naam, headings badlo.
- **Website Types:** har type ka naam, price, picture/video badlo,
  nayi type lagao ya delete karo. Picture/video upload bhi kar sakte ho.

## WhatsApp number / port badalna

- **WhatsApp number:** admin panel ki Settings se badlo (asli tareeqa yahi
  hai). Ya `data.json` mein `whatsappNumber` badal do.
- **Port:** server khud hosting wala port le leta hai. Apne computer par
  doosra port chahiye to: `PORT=8080 npm start`

## Yaad rakho

- `data.json` hi tumhara database hai — is ki copy (backup) kabhi kabhi
  apne paas save kar liya karo, taake orders mehfooz rahen.
- Password kisi ko mat batao. Admin login sirf footer wale naam se khulta hai.

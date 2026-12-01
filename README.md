# NubeStock website (GitHub Pages)

Ek single-page website: `index.html`. Koi build step ya package nahi chahiye.

## 1. Pehle ye 3 cheezein badlo (index.html ke sabse neeche)

`index.html` kholo aur `CONFIG` dhundo:

```js
var CONFIG = {
  whatsapp: "",   // digits only with country code, e.g. 919876543210
  email: "",      // e.g. hello@yourdomain.com
  message: "Hello, I would like a free demo of NubeStock."
};
```

- `whatsapp` mein apna number daalo, country code ke saath, bina `+` ya space ke (jaise `919876543210`). Isi se saare "Book a free demo" buttons WhatsApp kholenge.
- `email` daalo to "Write to us" link bhi dikhega. Sirf email daaloge to buttons email kholenge.
- Dono khaali rahe to buttons kahin nahi jaayenge. Publish karne se pehle zaroor bharo.

Footer mein "NubeOne Enterprises" naam hai. Agar alag naam chahiye to `index.html` mein search karke badal do.

## 2. GitHub par daalo

1. GitHub par **naya public repository** banao, jaise `nubestock-site`. Is repo mein sirf website rakhna, NubeStock ka source code nahi.
2. Folder mein `index.html` rakho aur Git Bash mein:
   ```
   git init
   git add index.html README.md
   git commit -m "Add NubeStock website"
   git branch -M main
   git remote add origin https://github.com/<tumhara-username>/nubestock-site.git
   git push -u origin main
   ```
3. GitHub par repo kholo, **Settings > Pages** par jao.
4. **Build and deployment > Source: Deploy from a branch**, **Branch: main**, **Folder: /(root)**, phir **Save**.
5. 1-2 minute baad site is address par chalu hogi:
   `https://<tumhara-username>.github.io/nubestock-site/`

(Agar repo ka naam `<tumhara-username>.github.io` rakho to site seedha `https://<tumhara-username>.github.io/` par aayegi.)

## 3. Apna domain lagana (optional)

1. **Settings > Pages > Custom domain** mein apna domain likho aur Save karo.
2. Domain ke DNS mein `www` ke liye **CNAME** record banao, jo `<tumhara-username>.github.io` par jaye.
3. Jab GitHub "DNS check successful" dikhaye, **Enforce HTTPS** ka tick lagao.

## 4. Baad mein badalna

- Naya screenshot ya video chahiye to image `index.html` ke saath folder mein rakho aur `<img src="dashboard.png" alt="...">` se lagao.
- Page par jo bill, dashboard ke numbers aur "Demo Traders" hain, wo sample (kalpanik) data hai.
- Fonts (Rozha One aur Hind) Google Fonts se internet par load hote hain. Agar load na ho to page kisi mamooli font mein dikhta hai, kaam phir bhi karta hai.
- Pricing section mein abhi koi rate nahi hai ("book a demo and we will quote"). Plans tay hone par `Simple monthly pricing` wale section mein jod do.
- FAQ ke jawab sirf wahi baatein kahte hain jo software abhi karta hai. Phone app aur naye feature ban jaayein to FAQ aur features list update kar dena.

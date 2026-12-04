# KARARAS'S Chaska — Landing Page Statis (`kararas.my.id`)

Landing page statis sederhana, ringan, dan responsif untuk **KARARAS'S Chaska** — toko perlengkapan dapur, peralatan kopi dan teh, perlengkapan minuman, serta kebutuhan rumah tangga (tersedia di Shopee).

Dirancang khusus untuk deployment statis langsung melalui **Nginx** pada VPS **Ubuntu 24.04 LTS**, **Cloudflare DNS & Proxy**, dan **HTTPS** tanpa proses build, runtime backend, atau database.

---

## Struktur Proyek

```text
D:\landing_page\
├── index.html
├── style.css
├── script.js
├── assets/
│   ├── images/
│   │   ├── hero-kitchenware.svg
│   │   ├── product-espresso-maker.svg
│   │   ├── product-gooseneck-kettle.svg
│   │   ├── product-chemex-server.svg
│   │   ├── product-tea-set.svg
│   │   ├── product-oil-sprayer.svg
│   │   └── product-stainless-tumbler.svg
│   └── icons/
│       ├── favicon.svg
│       ├── kararas-mark.svg
│       ├── icon-arrow-right.svg
│       ├── icon-menu.svg
│       └── icon-close.svg
├── README.md
└── .gitignore
```

---

## Produk yang Ditampilkan

1. **Espresso Coffee Maker** — Mesin kopi espresso 20 Bar, kapasitas 1,6 liter, stainless steel, portafilter 51 mm.
2. **Gooseneck Drip Kettle** — Teko leher angsa 500 ml, stainless steel, gagang kayu.
3. **Chemex Coffee Server** — Teko kopi manual, kaca borosilikat, kapasitas 200–600 ml.
4. **European Tea Set** — Set keramik berisi 1 teko dan 4 cangkir.
5. **Kitchen Oil Sprayer** — Botol minyak semprot kaca 210 ml.
6. **Stainless Steel Tumbler** — Botol minum insulated 500 ml untuk minuman panas dan dingin.

---

## Daftar Prompt Foto AI (Pengganti Opsional WebP/JPG)

Saat revisi ini dibuat, kuota AI image generator sedang mencapai batas (`HTTP 429 RESOURCE_EXHAUSTED`), sehingga seluruh visual sementara menggunakan ilustrasi SVG produk kustom yang sesuai spesifikasi. Jika Anda ingin menggantinya dengan foto fotorealistis AI (WebP/JPG terkompresi) ke dalam `assets/images/`, gunakan prompt berikut:

1. **Hero (`hero-kitchenware.webp`, Landscape 16:9):**
   `Photorealistic commercial editorial photograph, landscape 16:9, modern minimalist kitchen countertop in warm honed stone and light oak wood styled with a stainless steel 20-bar espresso coffee maker, a gooseneck pour-over kettle with wooden handle, a borosilicate glass pour-over coffee carafe with wooden collar, ceramic teacups, and a matte insulated stainless steel tumbler. Soft natural morning sunlight on warm ivory plaster wall, warm coffee brown and terracotta accents, premium kitchenware catalog aesthetic, no text, no watermarks, no logos.`
2. **Espresso Coffee Maker (`product-espresso-maker.webp`, Square 1:1):**
   `Photorealistic commercial studio product photography, square 1:1, sleek brushed stainless steel 20-bar espresso coffee maker with visible pressure gauge, 1.6 liter transparent rear water tank, and 51 mm portafilter locked in place, on warm soft stone surface against warm ivory neutral backdrop, soft natural studio lighting, realistic metallic reflections, no text, no brand logo, no watermarks.`
3. **Gooseneck Drip Kettle (`product-gooseneck-kettle.webp`, Square 1:1):**
   `Photorealistic commercial studio product photography, square 1:1, 500 ml stainless steel gooseneck pour-over drip kettle with slender swan-neck spout, matte dark steel finish, and natural coffee-brown wooden handle and lid knob, resting on warm soft stone countertop against warm ivory background, soft natural side lighting, no text, no logos, no watermarks.`
4. **Chemex Coffee Server (`product-chemex-server.webp`, Square 1:1):**
   `Photorealistic commercial studio product photography, square 1:1, manual pour-over hourglass borosilicate glass coffee server carafe (200-600 ml size) with warm wooden collar and tied cord, subtle amber brewed coffee inside lower bulb, on warm soft stone surface with warm ivory neutral background, soft daylight glass refractions, no text, no logos, no watermarks.`
5. **European Tea Set (`product-tea-set.webp`, Square 1:1):**
   `Photorealistic commercial studio product photography, square 1:1, refined European ceramic tea set consisting of 1 elegant teapot with lid and 4 matching ceramic teacups with saucers in warm ivory and subtle terracotta trim, neatly arranged on warm soft stone surface against warm neutral studio backdrop, soft natural daylight, no text, no logos, no watermarks.`
6. **Kitchen Oil Sprayer (`product-oil-sprayer.webp`, Square 1:1):**
   `Photorealistic commercial studio product photography, square 1:1, modern 210 ml clear glass kitchen oil sprayer bottle filled with golden olive oil and sleek matte charcoal spray trigger nozzle, standing on warm soft stone surface against warm ivory neutral background, crisp glass highlights, natural soft lighting, no text, no labels, no watermarks.`
7. **Stainless Steel Tumbler (`product-stainless-tumbler.webp`, Square 1:1):**
   `Photorealistic commercial studio product photography, square 1:1, minimalist 500 ml double-wall insulated stainless steel tumbler bottle for hot and cold drinks in matte charcoal and brushed steel finish with subtle coffee-brown accent band, standing on warm soft stone surface against warm ivory neutral background, natural soft lighting, no text, no logos, no watermarks.`

---

## Preview Lokal & Deployment VPS (Nginx)

Menjalankan secara lokal:

```powershell
python -m http.server 8080 --bind 127.0.0.1
```

Unggah `index.html`, `style.css`, `script.js`, dan folder `assets/` ke `/var/www/kararas/` pada VPS Ubuntu 24.04 LTS, lalu sajikan sebagai berkas statis melalui Nginx (`root /var/www/kararas; index index.html;`), hubungkan `A @` dan `CNAME www` di Cloudflare, dan aktifkan Let's Encrypt Certbot + **Cloudflare Full (strict)**.

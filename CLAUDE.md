# CLAUDE.md — คู่มือประจำโปรเจกต์เว็บไซต์ J.A. Tech Entaneer

> ไฟล์นี้คือบันทึกส่งต่อสำหรับ Claude Code อ่านก่อนเริ่มทำงานทุกครั้ง
> เจ้าของโปรเจกต์ไม่ใช่โปรแกรมเมอร์ ต้องอธิบายเป็นภาษาไทยที่เข้าใจง่าย ทำทีละขั้น รอยืนยันก่อนไปต่อ

## ภาษาที่ใช้สื่อสาร
- ตอบเป็นภาษาไทยเสมอ อธิบายศัพท์เทคนิคเป็นไทย
- เจ้าของเพิ่งเริ่มเรียนเว็บ ทำตามคำแนะนำได้ แต่ต้องละเอียดและทีละขั้น
- ห้ามสมมุติข้อมูล ถ้าข้อมูลไม่พอให้ถามก่อน — โดยเฉพาะสเปกสินค้าและข้อมูลบริษัท (ลูกค้าอุตสาหกรรมตรวจสอบได้)

## เว็บไซต์นี้คืออะไร
- เว็บบริษัท J.A. Tech Entaneer — ผู้ผลิตฟิลเตอร์อุตสาหกรรมและงานวิศวกรรม จ.ลำพูน
- HTML + CSS + JavaScript ธรรมดา (ไม่ใช่ React/Next.js) — เลือกไว้เพราะเจ้าของดูแลเองได้ง่าย
- 2 ภาษา (ไทย/อังกฤษ) รวม 10 หน้า
- Deploy ผ่าน Cloudflare (Workers static assets + Workers Builds) เชื่อมกับ GitHub repo: jatentaneer/jat-en-website (ย้ายจาก Vercel เมื่อ 2026-10-29 ลบโปรเจกต์ Vercel แล้วเมื่อ 2026-11-14)
- โดเมนจริง: www.jat-en.com (SSL อัตโนมัติจาก Cloudflare) ส่วน jat-en.com (ไม่มี www) ถูก redirect 301 ไป www ด้วย Redirect Rule ใน Cloudflare (คงเส้นทางและพารามิเตอร์เดิม)
- DNS จัดการที่ Cloudflare (จดโดเมนที่ GoDaddy ชี้ name server มา Cloudflare) ระเบียนอีเมล Microsoft 365, `hr`, `erp` ต้องคงเป็น DNS only ห้ามเปิด Proxied

## โครงสร้างไฟล์
```
jat-en-website/
├── index.html              หน้าแรกไทย
├── 404.html                หน้า "ไม่พบหน้า" ภาษาไทย (Cloudflare ส่งให้อัตโนมัติ — ดูหมายเหตุหน้า 404 ด้านล่าง)
├── maintenance.html        หน้าปิดปรับปรุง (สำรอง ไม่ใช้ปกติ มี noindex กัน Google เก็บ)
├── background.png          รูปของ maintenance.html (ห้ามลบ ไม่งั้นหน้าสำรองพัง)
├── css/style.css           ไฟล์ตกแต่งเดียว ใช้ร่วมทุกหน้า (ทั้งไทยและอังกฤษ)
├── js/main.js              เมนูมือถือ
├── images/                 โลโก้ favicon รูปสินค้า รูปงาน
├── files/                  (เตรียมไว้สำหรับ Catalogue PDF ยังว่าง)
├── pages/                  หน้าย่อยภาษาไทย
│   ├── products.html
│   ├── services.html
│   ├── about.html
│   └── contact.html
├── en/                     หน้าภาษาอังกฤษทั้งหมด
│   ├── 404.html            หน้า "ไม่พบหน้า" ภาษาอังกฤษ (ใช้เมื่อลิงก์ผิดอยู่ใต้ /en/)
│   ├── index.html
│   ├── products.html
│   ├── services.html
│   ├── about.html
│   └── contact.html
├── sitemap.xml
├── robots.txt
├── wrangler.jsonc          ตั้งค่า Cloudflare (html_handling: drop-trailing-slash = URL ไม่มี .html — สำคัญ ดูกฎด้านล่าง; not_found_handling: 404-page = ใช้ 404.html ที่ใกล้ที่สุด)
├── _headers                security headers ของ Cloudflare (nosniff, X-Frame-Options, Referrer-Policy, Permissions-Policy, HSTS)
└── .assetsignore           รายชื่อไฟล์ที่ไม่เผยแพร่บน Cloudflare (CLAUDE.md, README.md ฯลฯ) — ไฟล์ใหม่ที่ไม่ใช่ส่วนของเว็บต้องเพิ่มชื่อที่นี่ ไม่งั้นจะเปิดได้สาธารณะ
```

## ลำดับส่วนในหน้าแรก (index.html และ en/index.html) — ห้ามสลับโดยไม่ถาม
1. Hero (แถบน้ำเงิน + Tagline + h1 + ปุ่ม 2 ปุ่ม)
2. สินค้า 8 กลุ่ม (section products, พื้นขาว) — **สินค้าอยู่ก่อนบริการ** (เจ้าของเลือกไว้)
3. บริการ 4 กลุ่ม (section services-home, พื้นฟ้าอ่อน)
4. ทำไมต้องเรา 3 ข้อ + แถบ EHEDG (section why-us, พื้นขาว)
5. footer

## โครงการ์ดสินค้าหน้าแรก (สำคัญเวลาเพิ่ม/แก้สินค้า)
การ์ดแต่ละใบใช้โครงนี้ (รูปด้านบน + กล่องข้อความด้านล่าง):
```html
<div class="card">
  <img src="images/xxx-1.jpg" alt="..." class="card-image">
  <div class="card-body">
    <h3>ชื่อสินค้า</h3>
    <p>คำอธิบาย</p>
  </div>
</div>
```
- สินค้าทุกกลุ่มมีรูปจริงแล้ว รวม Disk Filter (ไม่มี card-noimage แล้ว)
- หน้าอังกฤษใช้ `../images/` หน้าไทยใช้ `images/`

## กฎเหล็ก (เรียนรู้มาด้วยความยากลำบาก — ห้ามพลาดซ้ำ)

### 1. ลิงก์ที่เขียนใหม่ ให้ขึ้นต้นด้วย / (สำคัญที่สุด)
เพราะเว็บตั้งให้ตัด .html ออกจาก URL (`html_handling: "drop-trailing-slash"` ใน wrangler.jsonc) การเขียนลิงก์แบบชื่อไฟล์เฉย ๆ อาจทำให้เกิด 404 บนเว็บจริง (แต่ไม่เจอตอนทดสอบ Live Server)
- หน้าไทย: `/pages/products`, `/pages/contact`, หน้าแรก `/`
- หน้าอังกฤษ: `/en/products`, `/en/contact`, หน้าแรก `/en` (เว็บจริง redirect `/en/index.html` ไป `/en` จึงใช้ `/en` ใน sitemap, hreflang, canonical และลิงก์)
- ยกเว้น (ไม่ต้องแตะ): `tel:` `mailto:` และลิงก์ภายนอก (Google Maps, Facebook, LINE)
- หมายเหตุ: เมนูหลักเดิมในหน้า pages/ และ en/ (นอกจากหน้าแรก) ใช้ลิงก์แบบสัมพัทธ์ เช่น `products.html`, `../en/products.html` ซึ่งทำงานได้ปกติบนเว็บจริง (ตรวจแล้ว) ไม่ต้องแก้ให้ตรงกฎนี้ ใช้กฎนี้เฉพาะลิงก์ที่เพิ่มใหม่

### 2. เส้นทางไฟล์ในโฟลเดอร์ย่อย
ไฟล์ใน pages/ และ en/ อยู่ลึก 1 ชั้น ต้องใช้ `../` เรียกของนอกโฟลเดอร์
- CSS: `../css/style.css`
- รูป: `../images/xxx.jpg`
- ไฟล์หน้าแรก (index.html) อยู่ชั้นนอก เรียกตรง ๆ `css/style.css`, `images/xxx.jpg`

### 3. CSS อยู่ไฟล์เดียว
สี/ฟอนต์/ขนาดทั้งหมดอยู่ที่ css/style.css แก้ที่เดียวเปลี่ยนทั้งเว็บ ห้ามเขียน CSS ฝังในไฟล์ HTML

### 4. ระบบ 2 ภาษาต้องสมมาตร
แก้อะไรในหน้าไทย ต้องแก้หน้าอังกฤษคู่กันด้วย และมีปุ่มสลับภาษา (lang-switch) ที่ชี้ไปหน้าเดียวกันของอีกภาษา รวมถึง hreflang ใน <head>
ทุกหน้ามี canonical (ชี้ตัวเอง) + hreflang th/en + x-default (ชี้หน้าไทย) หน้าแรกอังกฤษใช้ `/en` ส่วนหน้าอื่นใช้แบบไม่มี .html ตัวอย่าง (หน้า products ภาษาไทย):
```html
<link rel="canonical" href="https://www.jat-en.com/pages/products">
<link rel="alternate" hreflang="th" href="https://www.jat-en.com/pages/products">
<link rel="alternate" hreflang="en" href="https://www.jat-en.com/en/products">
<link rel="alternate" hreflang="x-default" href="https://www.jat-en.com/pages/products">
```
หน้าใหม่ต้องเพิ่มใน sitemap.xml ด้วย

### 5. footer ซ้ำในทุกไฟล์
เป็นข้อจำกัดของ HTML ธรรมดา แก้ footer ต้องแก้ทั้ง 12 ไฟล์ (10 หน้าหลัก + 404.html + en/404.html)
footer มีบรรทัด Tagline (class="footer-tagline") อยู่ — เจ้าของเลือกเก็บไว้ ห้ามลบ

### 6. ห้ามเปลี่ยนขนาดตัวอักษรที่เจ้าของตั้งเอง
เจ้าของปรับขนาดบางจุดเองแล้ว เช่น .hero-eyebrow = 26px และ .hero h1
อย่า "แก้กลับ" หรือปรับขนาดพวกนี้ตอนจัดระเบียบโค้ด ถ้าจะเปลี่ยนต้องถามก่อน

### 7. ถามก่อนแก้หลายไฟล์หรือแก้ CSS ที่กระทบทั้งเว็บ
ก่อนแก้ style.css (กระทบทุกหน้า) หรือแก้หลายไฟล์รวดเดียว ให้อธิบายว่าจะทำอะไรบ้างและขอยืนยันก่อน
แก้ทีละอย่าง ทดสอบก่อน แล้วค่อยไปต่อ — อย่าแก้รวดเดียวหลายจุด

## ระบบดีไซน์ (ตาม Brand Book)
- สีหลัก (--navy): #004682 JA Deep Blue
- สีรอง (--blue): #1482BE JA Sky Blue
- พื้นอ่อน (--light-blue): #E8F2F9
- สีข้อความ (--text): #404040
- ฟอนต์หัวข้อ: Prompt / เนื้อความ: Sarabun (โหลดจาก Google Fonts ผ่าน preconnect + `<link>` ใน `<head>` ของทุกหน้า ก่อนบรรทัด style.css — ไม่ใช้ @import ใน CSS แล้ว หน้าใหม่ต้องใส่ 3 บรรทัดนี้ด้วย)
- ไอคอนใช้ SVG เส้น (Lucide) สีเดียว ห้ามใช้อีโมจิ
- ตัวแปรสีอยู่ที่ :root บนสุดของ style.css
- ข้อความจัดชิดซ้าย (ห้ามใช้ justify — ภาษาไทยจะเกิดช่องว่างกลางบรรทัด)

## แบรนด์
- ชื่อไทย: บริษัท เจ.เอ. เทค เอนทาเนีย จำกัด
- ชื่ออังกฤษ: J.A. Tech Entaneer Co., Ltd.  (สะกด Entaneer ห้ามเป็น Engineer)
- Tagline: Beyond the Filter — Engineering for You
- จุดขายหลัก: EHEDG (มาตรฐานสุขลักษณะยุโรป), ผลิตตามงานจริง, ตอบไวส่งตรงเวลา

## ข้อมูลติดต่อ
- โทร: 065-528-1599 | สำนักงาน: 053-584-699
- อีเมล: sales@jat-en.com
- LINE: @844grvis (ลิงก์ https://line.me/R/ti/p/@844grvis)
- Facebook: https://www.facebook.com/profile.php?id=61591400297939
- Google Maps: https://maps.app.goo.gl/QAvPvqw9hiEGKjkTA
- ที่อยู่: 128/7 หมู่ที่ 4 ตำบลป่าสัก อำเภอเมืองลำพูน จังหวัดลำพูน 51000
- เวลาทำการ: จันทร์–ศุกร์ 8:00–17:00
- ข้อมูลชุดนี้ซ้ำอยู่ใน Structured data (`<script type="application/ld+json">` LocalBusiness ใน `<head>` ของ index.html และ en/index.html) — ถ้าข้อมูลติดต่อเปลี่ยน ต้องแก้ตรงนั้นด้วย (นอกเหนือจาก footer 10 ไฟล์และหน้าติดต่อเรา)

## สินค้า 8 กลุ่ม (ตามลำดับที่แสดง)
1. Sintered Filter — ไส้กรองตะแกรงผนึกหลายชั้น
2. Filter Housing — ถังกรอง
3. Inline Filter — ฟิลเตอร์ในเส้นท่อ
4. Basket Strainer — ตะกร้ากรอง
5. Disk Filter — แผ่นกรอง
6. Cartridge Filter — ไส้กรองทรงกระบอก
7. Made to Order Filter — งานสั่งผลิตพิเศษ
8. งานอื่นๆ / Others

## บริการ 4 กลุ่ม
1. Filter Manufacturing — ผลิตฟิลเตอร์
2. Engineering Design — ออกแบบวิศวกรรม
3. Installation Service — งานติดตั้ง
4. Maintenance & Support — บำรุงรักษาและบริการหลังการขาย

## วิธีทำงาน (workflow)
เงื่อนไขจากเจ้าของ: ก่อน Push ทุกครั้ง ต้องสรุปสิ่งที่แก้และรอเจ้าของอนุญาตก่อนเสมอ และใส่ข้อความอธิบายการเปลี่ยนแปลงใน Commit ทุกครั้ง

1. แก้ไฟล์ในโฟลเดอร์นี้
2. ทดสอบด้วย Live Server ในเครื่องก่อน
3. Commit + Push ผ่าน Git → Cloudflare Workers Builds สร้างเว็บใหม่อัตโนมัติภายในไม่กี่นาที
4. ถ้าพัง: ย้อนกลับที่ Cloudflare → Workers & Pages → jat-en-website → Deployments (rollback ไปเวอร์ชันก่อนหน้า) หรือ git revert

## สถานะปัจจุบัน (เสร็จแล้ว)
- เว็บ 2 ภาษา 10 หน้า ครบ ใช้งานจริง
- SEO พื้นฐาน: sitemap, robots.txt, hreflang, title/description มีคำค้น
- เชื่อม Google Search Console + ส่ง sitemap แล้ว (Google เก็บหน้าแล้ว)
- ปุ่ม LINE, favicon, เมนูมือถือ, sticky header ทำงานถูกต้อง
- รูปสินค้าครบทุกกลุ่ม (รวม Disk Filter)
- ระบบนับผู้เข้าชม: Cloudflare Web Analytics แบบ Automatic setup (Cloudflare ฉีดสคริปต์ให้เองตอนส่งหน้าเว็บ จึง **ไม่มีสคริปต์นับสถิติในไฟล์ HTML** หน้าใหม่ไม่ต้องใส่อะไรเพิ่ม) ดูสถิติที่ Cloudflare → Observability → Analytics → Web analytics ส่วน Vercel Analytics เลิกใช้แล้ว (ลบสคริปต์ `/_vercel/insights/script.js` ออกเมื่อ 2026-10-29)
- ไฟล์ _headers มี security headers (nosniff, X-Frame-Options, Referrer-Policy, Permissions-Policy, HSTS แบบไม่มี includeSubDomains เพราะ hr/erp เป็นโดเมนย่อยแยก) ยังไม่มี CSP
- ภาพพรีวิวตอนแชร์ลิงก์ (Open Graph): ทุกหน้ามีแท็ก og:* + twitter:card ท้าย `<head>` ใช้ภาพเดียวกัน `images/og-image.jpg` (1200x630 โลโก้ + ข้อความ + รูป cartridge-filter-2) og:title/og:description/og:url ต้องตรงกับ title/description/canonical ของหน้านั้น — หน้าใหม่ต้องใส่ชุดนี้ด้วย ถ้าแก้ title/description ให้แก้ og: คู่กัน
- รูปสินค้ามี loading="lazy" (ยกเว้นโลโก้) favicon เป็นสี่เหลี่ยม 192x192
- หน้า maintenance.html มี noindex
- หน้า 404 (404.html, en/404.html): Cloudflare ส่งให้อัตโนมัติพร้อมสถานะ 404 เมื่อเปิดลิงก์ที่ไม่มีอยู่ (ลิงก์ใต้ /en/ ได้หน้าอังกฤษ ที่เหลือได้หน้าไทย) หน้านี้เปิดได้จากทุกโฟลเดอร์ จึง **ใช้ลิงก์และไฟล์แบบขึ้นต้นด้วย / ทั้งหมด** (/css/style.css, /images/logo.jpg) มี noindex และตั้งใจไม่ใส่ canonical / hreflang / Open Graph และไม่อยู่ใน sitemap — เป็นข้อยกเว้นของกฎข้อ 4

## ข้อควรระวังเรื่องบริการ/โฮสต์
- เว็บย้ายจาก Vercel Hobby (ข้อกำหนดให้ใช้ส่วนตัวที่ไม่ใช่เชิงพาณิชย์) มา Cloudflare เมื่อ 2026-10-29 และลบโปรเจกต์ Vercel พร้อม vercel.json / .vercelignore แล้วเมื่อ 2026-11-14 — ตอนนี้ไม่มีโฮสต์สำรอง ถ้าเว็บพังให้ย้อนเวอร์ชันที่ Cloudflare (Deployments) หรือ git revert
- โครงสร้างบน Cloudflare: www.jat-en.com = Custom Domain ของ Worker `jat-en-website`; jat-en.com = A `192.0.2.0` แบบ Proxied (ค่าสมมุติ) + Redirect Rule `root to www` (301 คงเส้นทางและพารามิเตอร์) — ห้ามลบระเบียน A นี้ ไม่งั้น jat-en.com จะเข้าไม่ได้
- ควรเปิด 2FA ที่ GitHub, Cloudflare และ GoDaddy และเปิดต่ออายุโดเมนอัตโนมัติ (โดเมนหมดอายุ 2028-02-26)
- อีเมลบริษัทใช้ Microsoft 365 มี SPF (`-all`), DKIM (CNAME selector1/selector2._domainkey, DNS only) และ DMARC (`p=none` รายงานเข้า Cloudflare → Email → DMARC Management) ครบแล้วเมื่อ 2026-10-29 — ทดสอบส่งเข้า Gmail ผ่านทั้ง 3 อย่าง
  - รายงาน 30 วัน (2026-12-17): อีเมลจริงผ่าน 128/130 ฉบับ ระบบ HR ไม่ส่งอีเมล (เจ้าของยืนยัน) ที่ไม่ผ่าน 2 ฉบับมาจาก IP 35.174.145.124 (`us.cloud-sec-av.com` ระบบสแกนอีเมลของ Check Point ที่ลูกค้ารายหนึ่งใช้คู่กับ Microsoft 365) ไม่ใช่การปลอมอีเมล
  - เจ้าของเลือกคง `p=none` ไว้ก่อน เพราะถ้าเป็น `quarantine` Microsoft 365 ของลูกค้ารายนั้นอาจกักอีเมลเราไว้โดยผู้รับไม่เห็น — ก่อนเปลี่ยนควรหาว่าเป็นลูกค้ารายไหน (อีเมลที่ส่งออกวันที่ 7 พ.ย., 24 พ.ย., 5–6 ธ.ค. 2026) แล้วขอให้ IT ลูกค้าอนุญาต jat-en.com
- ถอดแอป Vercel ออกจาก GitHub แล้ว (2026-12-17) แอปที่เหลือของ Cloudflare ห้ามถอน เพราะใช้ deploy เว็บ

## งานที่เหลือ (ยังไม่ทำ)
1. เติมสเปก/จุดเด่นแต่ละกลุ่มสินค้า (รอเจ้าของกรอกข้อมูลในแบบฟอร์ม Word แล้วเอามาลงหน้า products ทั้ง 2 ภาษา)
2. ส่วน "ตัวอย่างผลงาน" ในหน้าบริการ — **ตอนนี้ services.html ทั้งไทยและอังกฤษยังไม่มีส่วนนี้**
   แผน: เพิ่มส่วนแสดงงานตัวอย่าง 8 งาน งานละ 1 รูป + คำอธิบายสั้น ทั้ง 2 ภาษา (ยังไม่ได้เตรียมรูป)
   ชื่อไฟล์รูปที่วางแผนไว้ + คำอธิบาย:
   - work-installation-1.jpg → ติดตั้งระบบกรองในไลน์ผลิต พร้อมทดสอบการทำงาน / Filtration system installation and commissioning
   - work-repair-1.jpg → งานซ่อมถังกรองในไลน์ผลิต / Filter vessel repair on production lines
   - work-dismantle-1.jpg → งานรื้อถอนอุปกรณ์ต่างๆ ของถังกรอง / Dismantling of filter vessel components
   - work-glasstube-1.jpg → งานเปลี่ยนท่อหลอดแก้ว / Glass tube replacement
   - work-acidline-1.jpg → เดินไลน์ท่อส่งสารเคมี Acid CIP System Cleaner / Acid CIP cleaning chemical pipeline installation
   - work-watertreatment-1.jpg → งานปรับปรุงระบบน้ำ Water Treatment / Water treatment system improvement
   - work-welding-1.jpg → เชื่อมท่อรอยรั่ว Plate Heat Exchanger / Plate heat exchanger leak welding
   - work-modify-1.jpg → โมดิฟายที่วางปั๊มสารเคมีและที่ยึดแนวท่อสแตนเลส / Modification of chemical pump mounts and stainless pipe supports
3. Catalogue PDF ให้ดาวน์โหลด (ไฟล์ไปไว้ในโฟลเดอร์ files/)
4. SEO ระยะยาว: แยกหน้าสินค้าทีละกลุ่ม (ทำเมื่อข้อมูลสเปกพร้อม), ลงไดเรกทอรีธุรกิจไทย
5. รอ Google Business Profile ยืนยันผ่าน (ส่งวิดีโอแล้ว รอผล)

## เตรียมรูปเสมอ
รูปใหม่ทุกรูป: ตั้งชื่อภาษาอังกฤษตัวเล็ก ไม่มีเว้นวรรค (ใช้ - คั่น), ย่อที่ squoosh.app
(ด้านยาว 1200px, MozJPEG, Quality 75), เอาเข้าโฟลเดอร์ images/
รูปในหน้าสินค้า/การ์ดให้ใส่ `loading="lazy"` ด้วย (ยกเว้นโลโก้ในส่วนหัว)

# Event Rental

เว็บไซต์ต้นแบบเช่าอุปกรณ์อีเวนต์ ใช้ Tailwind CSS v4 และ JavaScript

## เริ่มใช้งาน

เปิด `index.html` ในเบราว์เซอร์ได้ทันที โดยต้องมีโฟลเดอร์ `assets` อยู่ด้วย

## แก้ไขสไตล์

```sh
pnpm install
pnpm run build
```

ใช้ `pnpm run dev` เพื่อเฝ้าดูไฟล์และ build เมื่อแก้ไข

- `src/styles.css`: สไตล์ component ใช้ Tailwind `@apply` ร่วมกับค่าขนาดและ breakpoint เดิม
- `assets/styles.css`: CSS ที่ build แล้ว ใช้แสดงหน้าเว็บโดยไม่ต้องโหลด Tailwind จาก CDN
- `index.html`: โครงหน้าเว็บและ JavaScript รวมถึง template ของสินค้า

นำเข้าเฉพาะ theme และ utilities ของ Tailwind เพื่อรักษาค่าเริ่มต้นของ element ในต้นแบบเดิม
หลังแก้ไข HTML หรือ CSS ให้ build และนำ `assets/styles.css` ไปใช้งานพร้อม `index.html`

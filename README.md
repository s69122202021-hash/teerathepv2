# IGNITE GARAGE — Set Logic Product Filter

เว็บไซต์ร้านแต่งรถ (ไฟ / เครื่องยนต์ / ท่อไอเสีย) ที่สาธิตการใช้ **ทฤษฎีเซต (Set Theory)** จากวิชาคณิตศาสตร์ดิสครีต มากรองและแนะนำสินค้า

- **A** = เซตสินค้าลดราคา (discount = true)
- **B** = เซตสินค้าแนะนำ (recommended = true)
- **U** = เซตสินค้าทั้งหมดในร้าน

รองรับการดำเนินการ: `A`, `B`, `U`, `A ∪ B`, `A ∩ B`, `A − B`, `B − A`, `A′`, `B′`

## โครงสร้างไฟล์

```
ignite-garage/
├── index.html   → โครงหน้าเว็บ (โลโก้ นำทาง หมวดหมู่ Set Console กริดสินค้า)
├── style.css    → สี ธีม ฟอนต์ และเลย์เอาต์ทั้งหมด
├── script.js    → ข้อมูลสินค้า + Set Logic Functions + การแสดงผล
└── README.md
```

## รันบนเครื่องตัวเอง

เปิดไฟล์ `index.html` ด้วยเบราว์เซอร์ได้เลย ไม่ต้องติดตั้งอะไรเพิ่ม (ไม่มี build step)

## อัปโหลดขึ้น GitHub

```bash
# 1) เข้าโฟลเดอร์โปรเจกต์
cd ignite-garage

# 2) init git และ commit ครั้งแรก
git init
git add .
git commit -m "Initial commit: IGNITE GARAGE set logic product filter"

# 3) สร้าง repo เปล่าบน GitHub ก่อน (ผ่านเว็บ github.com/new)
#    แล้วเชื่อม remote (แก้ <username>/<repo> ให้ตรงของคุณ)
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

## เปิดเป็นเว็บไซต์ฟรีด้วย GitHub Pages

1. ไปที่ repo บน GitHub → **Settings → Pages**
2. หัวข้อ **Build and deployment** เลือก Source = `Deploy from a branch`
3. เลือก Branch = `main`, Folder = `/root` แล้วกด **Save**
4. รอสักครู่ เว็บจะออนไลน์ที่ `https://<username>.github.io/<repo>/`

## จุดที่ควรดูในโค้ด (Set Logic Functions)

ไฟล์ `script.js` มีฟังก์ชันเซตหลักดังนี้:

```js
const setA = () => products.filter(p => p.discount);      // A
const setB = () => products.filter(p => p.recommended);   // B

function union(setX, setY) { ... }        // A ∪ B
function intersection(setX, setY) { ... } // A ∩ B
function difference(setX, setY) { ... }   // A − B
function complement(setX, universe) { ... } // A′ = U − A
```

ทุกครั้งที่กดปุ่มในหน้าเว็บ ฟังก์ชัน `computeSet(op)` จะเรียกใช้ฟังก์ชันเซตข้างต้นเพื่อกรองสินค้า แล้วอัปเดตทั้งจำนวนสมาชิก (`|A|`, `|B|`, `|A∩B|`) และกริดสินค้าที่แสดงผลจริง

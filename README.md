# OH My Tree! ต้นนี้ต้องจึ้ง 🎄

กิจกรรมตกแต่งต้นคริสต์มาสดิจิทัลบนจอทีวีทัชสกรีน (แนวนอน)

- เลือกต้นไม้และพื้นหลัง แตะของตกแต่งแล้วระบบวางบนต้นให้อัตโนมัติ หรือลากไปวางเอง
- ✏️ พิมพ์ข้อความเอง เลือกฟอนต์ สี และสไตล์ได้
- 🧑‍🎄 สร้างตัวละครเสมือนตัวเองมายืนถ่ายรูปกับต้นไม้
- 📸 ถ่ายรูป แล้วสแกน QR Code ด้วยมือถือเพื่อเก็บภาพ

ทั้งหมดอยู่ในไฟล์เดียว: `index.html`

## 1. เอาขึ้น GitHub Pages

1. สร้าง repository ใหม่บน GitHub (เช่น `oh-my-tree`) แบบ Public
2. อัปโหลดไฟล์ `index.html` และ `README.md` (ปุ่ม **Add file → Upload files**)
3. ไปที่ **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save
4. รอ 1–2 นาที จะได้ลิงก์ประมาณ `https://<ชื่อผู้ใช้>.github.io/oh-my-tree/`

## 2. ตั้งค่า Cloudinary สำหรับ QR Code

QR Code ทำงานโดยอัปโหลดรูปไปเก็บที่ Cloudinary แล้วสร้าง QR ที่ลิงก์ไปยังรูปนั้น

1. สมัครบัญชีฟรีที่ <https://cloudinary.com> (แนะนำให้ใช้บัญชีแยกสำหรับงานนี้)
2. ดู **Cloud name** ที่หน้า Dashboard
3. ไปที่ **Settings (⚙️) → Upload → Upload presets → Add upload preset**
   - **Signing mode: Unsigned** ← สำคัญ
   - ตั้งชื่อ preset เช่น `ohmytree`
   - (แนะนำ) ใน Upload Manipulations / Incoming transformation จำกัดขนาด เช่น limit 1600×2200
   - Save
4. เปิด `index.html` หา `CONFIG` ด้านบนของสคริปต์ แล้วใส่ค่า:

```js
cloudinary: {
  cloudName: 'ชื่อ-cloud-ของคุณ',
  uploadPreset: 'ohmytree',
  folder: 'ohmytree'
}
```

5. อัปโหลด `index.html` ที่แก้แล้วขึ้น GitHub อีกครั้ง

ถ้าไม่ได้ตั้งค่า (หรือเน็ตหลุด) หน้าผลลัพธ์จะขึ้นว่า "ตอนนี้สร้าง QR ไม่ได้" และบอกให้ถ่ายรูปหน้าจอแทน เกมยังเล่นได้ตามปกติ

> ⚠️ Upload preset แบบ Unsigned หมายความว่าใครก็ตามที่รู้ Cloud name และชื่อ preset อัปโหลดรูปเข้าบัญชีนี้ได้
> หลังจบงานแนะนำให้ปิด/ลบ preset นี้ และลบรูปในโฟลเดอร์ `ohmytree` ถ้าไม่ต้องการเก็บไว้

## 3. ใช้งานบนจอทีวี

- เปิดลิงก์ GitHub Pages ด้วย Chrome / Edge แล้วกดปุ่ม ⛶ (เต็มจอ) หรือใช้ kiosk mode
- เปิดคีย์บอร์ดบนจอ (On-screen / Touch keyboard) และเพิ่มภาษาไทย เพื่อให้พิมพ์ข้อความได้
- ทดสอบก่อนงาน: เล่น 1 รอบ → ถ่ายรูป → สแกน QR ด้วยมือถือ แล้วเปิดรูปให้ได้

## ปรับแต่งเพิ่มเติม (ใน `CONFIG`)

| ค่า | ความหมาย |
|---|---|
| `idleSeconds` | ไม่มีการแตะกี่วินาทีจึงถามว่ายังเล่นอยู่ไหม (0 = ปิด) |
| `idleCountdown` | นับถอยหลังก่อนเริ่มใหม่ให้คนถัดไป |
| `galleryMax` | จำนวนภาพที่เก็บในแกลเลอรีของเครื่อง |
| `exportScale` | ขนาดภาพที่บันทึก (2 = 1600×2160 px) |

# PMSM Drive Simulator — Space-Vector Control

เว็บจำลองการทำงานของมอเตอร์ **PMSM (Permanent-Magnet Synchronous Motor)** แบบไฟล์เดียว
ลากเวกเตอร์แรงดันอินเวอร์เตอร์ (ลูกศรสีฟ้า) เพื่อหมุนโรเตอร์ พร้อมกราฟสัญญาณ real-time
ของ Back-EMF, แรงดันอินเวอร์เตอร์, กระแสเฟส และสัญญาณ Hall

> ไฟล์เดียวจบ ไม่มี dependency / ไม่ต้องต่อเน็ต — เปิด `index.html` ในเบราว์เซอร์ได้เลย

## คุณสมบัติ (Features)

- **ลากเวกเตอร์แรงดัน** บนตัวมอเตอร์เพื่อกำหนดทิศทางและขนาด (จำกัดด้วยวง `Vmax`)
- โหมด **Manual drag** (คุมเวกเตอร์เอง) และ **Auto-spin** (เวกเตอร์หมุนเองตามความถี่ที่ตั้ง, ค่าลบ = กลับทาง)
- กราฟ real-time 4 จอ: **BEMF**, **Volt inverter**, **Current** (3 เฟส a/b/c) และ **Hall** (สัญญาณดิจิทัล 6-step)
- ไฟ LED เซ็นเซอร์ Hall บนตัวมอเตอร์ + แสดงรหัส Hall และ commutation sector แบบสด
- **Tab 2: Block C Code** สำหรับเขียน C code แยกตาม block ของระบบจำลอง
- เก็บโค้ดของแต่ละ block แยกกันในเบราว์เซอร์ ทำให้แก้ไขและรีเซ็ตเฉพาะ block ได้อิสระ
- ช่องกรอกค่า **R motor** ปรับได้ทันที
- ปรับ `Vmax`, โหลด `T_load`, ความเร็ว auto-spin ได้

## โมเดลทางฟิสิกส์ (Model)

ใช้สมการ space-vector จริงในกรอบ αβ คงที่:

- Back-EMF: `e = ω·λm` ตั้งฉ​ากกับฟลักซ์โรเตอร์ (นำหน้า 90°)
- สมการสเตเตอร์: `v = R·i + L·di/dt + e` (อินทิเกรตด้วย backward-Euler ให้เสถียร)
- ทอร์ก: `T = (3/2)·P·λm·iq`
- กลศาสตร์: `J·dω/dt = T − B·ω − T_load`
- 3 phase จาก inverse Clarke (amplitude-invariant)
- Hall 3 ตัว เว้น 120° → รหัส 6-step มาตรฐาน

ค่าตั้งต้น: `P = 1`, `R = 0.6 Ω`, `L = 12 mH`, `λm = 0.5 Wb`, `J = 0.02`, `B = 0.02`

## วิธีใช้งานในเครื่อง (Run locally)

เปิดไฟล์ `index.html` ด้วยเบราว์เซอร์โดยตรง หรือเสิร์ฟแบบ static:

```bash
python3 -m http.server 8000
# เปิด http://localhost:8000
```

จากนั้น:

1. ใช้แท็บ **Simulator** สำหรับดูระบบจำลองเดิม
2. ใช้แท็บ **Block C Code** เพื่อแก้ C code ของแต่ละ block เช่น command, inverter, BEMF, current, hall และ mechanics
3. โค้ดแต่ละ block จะถูกจำใน `localStorage` ของเบราว์เซอร์อัตโนมัติ

## Deploy บน GitHub Pages

1. Push โค้ดขึ้น repo (ดูคำสั่งด้านล่าง)
2. ไปที่ **Settings → Pages**
3. Source: เลือก branch `main`, folder `/ (root)` แล้ว Save
4. รอสักครู่ เว็บจะออนไลน์ที่ `https://<username>.github.io/<repo>/](https://atikanmk.github.io/03_Motor_sim/`

## License

ใส่ไลเซนส์ตามต้องการ (เช่น MIT) — โปรเจกต์นี้เป็นของผู้สร้าง

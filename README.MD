IoT Sensor Dashboard

ระบบ monitor ข้อมูล IoT แบบ real-time ที่เก็บค่าอุณหภูมิและความชื้นผ่าน MQTT บันทึกลงฐานข้อมูลแบบ time-series แล้วแสดงผลบนหน้า dashboard พร้อมระบบแจ้งเตือนเมื่อค่าเกินเกณฑ์

เป็นโปรเจกต์ฝึกเรียนรู้บนเส้นทางสู่สายงาน IoT Backend → Data Engineer

dashboard

<!-- ใส่รูป screenshot หน้า dashboard ไว้ที่ docs/dashboard.png -->
สถาปัตยกรรมระบบ
┌──────────────┐  MQTT publish   ┌──────────────┐  MQTT subscribe  ┌───────────────┐
│ publisher.js │ ──────────────► │  MQTT Broker │ ───────────────► │ subscriber.js │
│ (เซ็นเซอร์จำลอง)│  ทุก 2 วินาที    │  (HiveMQ)    │                  │               │
└──────────────┘                 └──────────────┘                  └───────┬───────┘
                                                                           │ INSERT
                                                                           ▼
┌──────────────┐  fetch + API key  ┌──────────────┐   SELECT   ┌────────────────────────┐
│  Dashboard   │ ────────────────► │  server.js   │ ─────────► │ PostgreSQL+TimescaleDB │
│ (index.html) │ ◄──── JSON ────── │  (Express)   │ ◄───────── │       (Docker)         │
└──────────────┘  ทุก 3 วินาที        └──────────────┘            └────────────────────────┘

การไหลของข้อมูล: เซ็นเซอร์ → MQTT broker → subscriber → ฐานข้อมูล → REST API → dashboard

MQTT broker ทำหน้าที่เป็นตัวกลาง (decoupling) ทำให้ publisher กับ subscriber ไม่ต้องคุยกันโดยตรง จะเพิ่มเซ็นเซอร์หรือเพิ่มตัวรับข้อมูลก็ได้โดยไม่ต้องแก้โค้ดเดิม

ความสามารถของระบบ
กราฟ real-time — กราฟเส้นด้วย Chart.js อัปเดตทุก 3 วินาที โดยอัปเดตกราฟเดิมแทนการสร้างใหม่ซ้อนกัน
แจ้งเตือนเมื่อค่าเกินเกณฑ์ — ถ้าอุณหภูมิตั้งแต่ 35°C ขึ้นไป จะแสดงเป็นตัวอักษรสีแดง พร้อมคำเตือนและวิธีแก้ปัญหา
ป้องกัน API ด้วย API key — /api/readings มี middleware ของ Express ตรวจ header x-api-key ถ้าไม่มีหรือไม่ถูกต้องจะตอบกลับ 401
จัดการ error — ดักจับ error ของฐานข้อมูลด้วย try/catch แล้วตอบกลับ 500 แทนการปล่อยให้ request ค้าง
แยกความลับออกจากโค้ด — รหัสผ่านฐานข้อมูลและ API key เก็บไว้ในไฟล์ .env (ไม่ขึ้น GitHub)
ป้องกัน SQL injection — ใช้ parameterized query ($1) ผ่าน node-postgres
เทคโนโลยีที่ใช้
ส่วน	เทคโนโลยี
รับส่งข้อความ	MQTT (mqtt npm), broker สาธารณะ broker.hivemq.com
Backend	Node.js (ES Modules), Express
ฐานข้อมูล	PostgreSQL + TimescaleDB (รันใน Docker)
เชื่อมฐานข้อมูล	pg (node-postgres)
Frontend	Vanilla JS (fetch, DOM), Chart.js (CDN)
ตั้งค่า	dotenv
เครื่องมือพัฒนา	concurrently (รันทุก service ด้วยคำสั่งเดียว)
โครงสร้างไฟล์
sensor-collector/
├── sensor.js          # เซ็นเซอร์จำลอง: readTemperature() / readHumidity()
├── publisher.js       # อ่านค่าเซ็นเซอร์ แล้ว publish เป็น JSON ไปที่ MQTT ทุก 2 วินาที
├── subscriber.js      # subscribe MQTT แล้ว INSERT ข้อมูลลง PostgreSQL
├── db.js              # เชื่อมต่อฐานข้อมูลด้วย pg.Pool (อ่านค่าจาก .env)
├── server.js          # Express server: ให้บริการหน้าเว็บ + GET /api/readings
├── public/
│   └── index.html     # หน้า dashboard: กราฟ, รายการข้อมูล, การแจ้งเตือน
├── .env.example       # ตัวอย่างไฟล์ตั้งค่าตัวแปร
└── package.json
วิธีติดตั้งและรัน
สิ่งที่ต้องมี
Node.js เวอร์ชัน 18 ขึ้นไป
Docker Desktop
1. Clone และติดตั้ง package
bash
git clone https://github.com/earthprommintra/sensor-dashboard.git
cd sensor-dashboard
npm install
2. ตั้งค่าตัวแปร

copy ไฟล์ตัวอย่างแล้วใส่ค่าของตัวเอง:

bash
cp .env.example .env
ตัวแปร	ความหมาย
DB_HOST	ที่อยู่ฐานข้อมูล (ค่าเริ่มต้น localhost)
DB_PORT	port ของฐานข้อมูล (ค่าเริ่มต้น 5432)
DB_USER	ชื่อผู้ใช้ฐานข้อมูล
DB_PASSWORD	รหัสผ่านฐานข้อมูล
DB_NAME	ชื่อฐานข้อมูล
API_KEY	รหัสลับที่ใช้เรียก /api/readings
3. สร้างฐานข้อมูล (ทำครั้งแรกครั้งเดียว)
bash
docker run -d --name my-timescaledb -p 5432:5432 \
  -e POSTGRES_PASSWORD=<รหัสผ่านของคุณ> \
  timescale/timescaledb:latest-pg16

สร้างตาราง:

bash
docker exec -it my-timescaledb psql -U postgres
sql
CREATE TABLE sensor_readings (
    id SERIAL PRIMARY KEY,
    temperature REAL,
    humidity REAL,
    recorded_at TIMESTAMPTZ
);
4. รันระบบ
bash
docker start my-timescaledb   # เปิด Docker Desktop ก่อนเสมอ
npm run dev                   # รัน server + publisher + subscriber พร้อมกัน

เปิด http://localhost:3000

⚠️ ต้องใส่ API key ใน public/index.html (header x-api-key ในคำสั่ง fetch) ให้ตรงกับใน .env

API
GET /api/readings?limit=N

คืนค่าข้อมูลล่าสุด N แถว (ค่าเริ่มต้น 20) เรียงจากใหม่ไปเก่า

Header ที่ต้องแนบ: x-api-key: <API key ของคุณ>

bash
curl -H "x-api-key: <API key ของคุณ>" "http://localhost:3000/api/readings?limit=5"
Status	ความหมาย
200	สำเร็จ ได้ array ข้อมูลกลับมา
401	ไม่มี API key หรือ key ไม่ถูกต้อง
500	ฐานข้อมูลมีปัญหา
ปัญหาที่เจอและวิธีแก้

ปัญหาจริงที่เจอระหว่างพัฒนาโปรเจกต์นี้ และวิธีที่ใช้แก้

อาการ	สาเหตุจริง	วิธีแก้
กราฟไม่แสดงเลย	getElementById('tempchart') ไม่ตรงกับ id="tempChart" — JavaScript สนใจตัวพิมพ์เล็ก-ใหญ่	ตั้งชื่อ id ให้ตรงกันเป๊ะ
หน้าเว็บแสดงข้อมูลชุดเดิมไม่อัปเดต	รัน npm run dev ก่อนที่ container ฐานข้อมูลจะพร้อม subscriber เลยบันทึกข้อมูลไม่ได้	รัน docker start my-timescaledb ก่อน npm run dev เสมอ
publisher ทำงานเงียบ ไม่มี log อะไรเลย	เชื่อมต่อ test.mosquitto.org ไม่ได้ (ETIMEDOUT) แต่มองไม่เห็นเพราะไม่มีตัวดัก error	เพิ่ม client.on('error', ...) ไว้นอก callback ของ connect เพื่อให้เห็น error แล้วเปลี่ยนไปใช้ broker.hivemq.com (publisher และ subscriber ต้องใช้ broker ตัวเดียวกัน)
request ค้างเมื่อฐานข้อมูลล่ม	route ไม่มีการจัดการ error	ครอบ query ด้วย try/catch แล้วตอบกลับ 500
ReferenceError: x is not defined	วงเล็บ } ผิดตำแหน่ง ทำให้ฟังก์ชันปิดเร็วเกินไป โค้ดเลยหลุดออกนอก scope ของตัวแปร	เช็คคู่วงเล็บและการเยื้องบรรทัด
ได้ 401 ทั้งที่ใส่ key แล้ว	เขียน option เป็น header / Headers แทน headers — fetch จะเพิกเฉยต่อ option ที่ไม่รู้จักแบบเงียบ ๆ	ตรวจใน DevTools → Network → Request Headers ว่า x-api-key ถูกส่งไปจริง
git push ล้มเหลว ขึ้น remote: fatal error in commit_refs	ปัญหาชั่วคราวฝั่ง GitHub	ลอง push ซ้ำ
วิธี debug ที่ใช้

แยกตรวจทีละชั้นแทนการเดา: frontend (Console / Network tab) → ผลลัพธ์จาก API → ฐานข้อมูล (psql) → log ของ backend → การเชื่อมต่อ MQTT

ข้อจำกัดที่รู้อยู่
API key ถูกเขียนไว้ตรง ๆ ใน public/index.html ใครเปิด DevTools ก็เห็นได้ API key เหมาะกับการคุยกันระหว่างเครื่องกับเครื่อง (เช่น ESP32 ส่งข้อมูลเข้า server) ส่วนหน้า dashboard ที่คนใช้งานควรใช้ระบบ login แบบ token แทน — วางแผนทำต่อไป
ข้อมูลเซ็นเซอร์ยังเป็นข้อมูลจำลอง (sensor.js)
ใช้ MQTT broker สาธารณะที่ไม่มีการยืนยันตัวตนและไม่เข้ารหัส (TLS)
แผนพัฒนาต่อ
[x] กราฟ real-time (Chart.js)
[x] แจ้งเตือนเมื่อค่าเกินเกณฑ์
[x] ป้องกัน API ด้วย API key
[ ] ระบบ login (แทน key ที่เขียนไว้ในโค้ด)
[ ] Docker Compose สำหรับติดตั้งด้วยคำสั่งเดียว
[ ] เชื่อมเซ็นเซอร์จริง ESP32 + DHT22/SHT31 แทนตัวจำลอง
[ ] MQTT broker ส่วนตัวพร้อม TLS
สิ่งที่ได้เรียนรู้
JavaScript แบบ async: event loop, Promise, async/await
การรับส่งข้อมูลแบบ publish/subscribe ด้วย MQTT และเหตุผลที่ broker ช่วยแยกระบบออกจากกัน
การรันฐานข้อมูลใน Docker, SQL และ parameterized query
การสร้าง REST API ด้วย Express, middleware และ HTTP status code
การจัดการความลับด้วย environment variables
การ debug อย่างเป็นระบบข้ามชั้น frontend, backend, ฐานข้อมูล และเครือข่าย
การใช้ Git และ GitHub
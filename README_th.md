# Distributed API Rate-Limiter & Load-Balancer Simulator (ระบบจำลองการจำกัดทราฟฟิกและกระจายโหลด API)

<a href="https://bhassakorn-git.github.io/Distributed-API-Rate-Limiter-Load-Balancer-Simulator/"><img src="https://img.shields.io/badge/Live%20Demo-Open%20Simulator-238636?style=for-the-badge" alt="Live Demo"></a>

**ภาษา:** [English](README.md) | ภาษาไทย

โปรเจกต์สาย **System Design** สำหรับโชว์บน GitHub Portfolio จำลองการทำงานของ **API Gateway** ที่ผสานกลไก **Rate Limiting 3 อัลกอริทึม** (`Token Bucket`, `Leaky Bucket`, `Sliding Window Counter`) เข้ากับ **Round-Robin Load Balancer** พร้อมระบบรับมือเมื่อเซิร์ฟเวอร์ล่ม (Failover) ครบทั้งหน้าเว็บจำลอง **2 ภาษา (EN / ไทย)** แบบเรียลไทม์ โค้ด Python พร้อม Unit Tests และเอกสาร Whitepaper เชิงคณิตศาสตร์ทั้งภาษาอังกฤษและภาษาไทย

## แผนผังสถาปัตยกรรมระบบ (System Architecture)

```mermaid
flowchart LR
    C[API Clients / Traffic Spike] --> GW[API Gateway]
    subgraph GW[API Gateway]
        RL[Rate Limiter\nToken / Leaky / Sliding Window]
        LB[Round-Robin Load Balancer\n+ Health Check]
        RL -- Allowed --> LB
    end
    RL -- Blocked --> R429[HTTP 429 Too Many Requests]
    LB --> S1[Server A]
    LB --> S2[Server B]
    LB --> S3[Server C]
```

## เปรียบเทียบอัลกอริทึมทั้ง 3 แบบ

| อัลกอริทึม | Time Complexity | Space Complexity | การรับมือ Traffic Burst | เหมาะกับงานแบบไหน |
| :--- | :---: | :---: | :--- | :--- |
| **Token Bucket** | $O(1)$ | $O(N)$ | ยอมให้เกิด Burst ได้ชั่วคราวไม่เกินความจุถัง | API ทั่วไปที่ยอมให้ผู้ใช้กดรัวเป็นช่วงสั้นๆ ได้ |
| **Leaky Bucket** | $O(1)$ | $O(N)$ | คุมความเร็วขาออกให้นิ่งสม่ำเสมอ | ป้องกันฐานข้อมูลหลังบ้านล่มจากทราฟฟิกกระชาก |
| **Sliding Window Counter** | $O(1)$ | $O(N)$ | ป้องกันช่องโหว่ยิงซ้ำตรงรอยต่อหน้าต่างเวลา | ระบบที่ต้องการคุมโควต้าแม่นยำและประหยัด RAM |

## โครงสร้างไฟล์ในโปรเจกต์

```text
api-rate-limiter-simulator/
├── index.html                      # หน้าเว็บ Simulator รองรับปุ่มสลับภาษา EN / ไทย
├── rate_limiter.py                 # โค้ด Python แกนหลัก (3 อัลกอริทึม + Load Balancer + APIGateway)
├── test_rate_limiter.py            # ชุดทดสอบ Unit Tests ครบ 5 กรณี (ใช้ FakeClock ไม่ต้อง sleep)
├── rate_limiter_whitepaper.pdf     # เอกสารวิชาการ LaTeX ฉบับภาษาอังกฤษ
├── rate_limiter_whitepaper_TH.pdf  # เอกสารวิชาการ LaTeX ฉบับภาษาไทย
├── README.md                       # เอกสารประกอบภาษาอังกฤษ
└── README_TH.md                    # เอกสารประกอบภาษาไทย
```

## วิธีใช้งานและทดสอบ

### 1. ทดลองเล่นหน้าเว็บ Simulator (สลับได้ทั้ง EN / ไทย)
เปิดไฟล์ `rate_limiter_simulator.html` ในเบราว์เซอร์ (หรือเปลี่ยนชื่อเป็น `index.html` เพื่อเปิดผ่าน **GitHub Pages**) กดปุ่ม **`EN | ไทย`** มุมขวาบนเพื่อสลับภาษาทั้งหน้าจอได้ทันที ลองปรับความเร็วทราฟฟิก สลับอัลกอริทึม กดปุ่ม **ยิงทราฟฟิกกระชาก (+40 req)** หรือคลิกที่การ์ด Server A/B/C เพื่อจำลองเหตุการณ์เซิร์ฟเวอร์ล่ม

### 2. รันชุดทดสอบ Unit Tests ฝั่ง Python
```bash
python -m unittest test_rate_limiter.py -v
```
ผลลัพธ์ที่คาดหวัง: ผ่านครบทั้ง 5 การทดสอบ (`Ran 5 tests in 0.001s — OK`) ครอบคลุมทั้ง Traffic Spike, การแยกโควต้าตาม Client, การป้องกันรอยต่อหน้าต่างเวลา และ Server Failover

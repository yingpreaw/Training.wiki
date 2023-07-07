🌻🌻CS SCreen🌻🌻
F-0001 
     🚩ตรวจสอบหน้าจอ CS Screen – [F1]All Message
         ❌ ไม่ผ่าน มี Defect 

     🚩ตรวจสอบในส่วน Promotion/Campaign เฉพาะที่ Campaign Type = SPC (Special Campaign) Benefit = RR, SW, UP 
          👉สามารถใช้ข้อมูลจาก Enterprise DB แทนการใช้ข้อมูลที่ AS400 ได้ถูกต้องตามรายการดังต่อไปนี้
         ❌ ไม่ผ่าน มี Defect 

     🚩ตรวจสอบเมื่อ select Promotion/Campaign (Campaign Detail) เฉพาะที่ Campaign Type = SPC (Special Campaign) Benefit = RR, SW, UP สามารถใช้ข้อมูลที่ Enterprise DB แทนการใช้ข้อมูลที่ AS400 ได้ถูกต้อง ตามรายการดังต่อไปนี้
         ❌ ไม่ผ่าน มี Defect 

F-0009 
     🚩ตรวจสอบ Day End: Check Campaign Action 
          👉ระบบสามารถทำการตรวจสอบ Action และ Set Flag = ‘AC’ ของ Customer Campaign เมื่อเข้าเงื่อนไข ได้ถูกต้อง
         ❌ ยังไม่ได้ส่งเข้า UAT

          👉ระบบสามารถทำการตรวจสอบ Customer Campaign ที่หมดอายุและ update สถานะของ Customer Campaign เป็น ‘E’ (Expire) ได้ถูกต้อง
         ❌ ยังไม่ได้ส่งเข้า UAT
 
🌻🌻SMS on Web🌻🌻 
F-0006 
     🚩ตรวจสอบหน้าจอ Manage Umay+ Web (SMS on Web) : Gen Target/Gen SMS (Day End) 
          ทำการแก้ไข เฉพาะที่ Campaign Type = SPC (Special Campaign) Benefit = RR, SW, UP 
          ให้ใช้ข้อมูลที่ Enterprise DB แทนการใช้ข้อมูลที่ AS400 โดยมีรายละเอียดดังนี้
          👉1. สามารถ Request Gen Target Campaign ได้ถูกต้อง ✅ 
               Day End: Gen Target Campaign - ระบบสามารถ Gen Target Campaign ได้ถูกต้อง ❌ ไม่ผ่าน มี Defect 
 
          👉2. สามารถ Request Gen Target Campaign & Send SMS (Day End) ได้ถูกต้อง ✅
   Day End: Gen Target Campaign - ระบบสามารถ Gen Target Campaign ได้ถูกต้อง  ❌ ไม่ผ่าน มี Defect 
   Day End: Gen Target SMS/Notification – ระบบสามารการตรวจสอบและ ส่ง Email Remind ได้ถูกต้อง ในวันถัดไป ❌ ไม่ผ่าน มี Defect 
   ถ้าทำการ Confirm ระบบสามารถทำการ Gen Target SMS/Notification และสามารถทำการส่ง SMS/Notification และส่ง Email Confirm ได้ถูกต้อง ❌ ไม่ผ่าน มี Defect 
   ถ้าทำการ Cancel ระบบสามารถยกเลิก และไม่ทำการ Gen Target SMS/Notification ได้ถูกต้อง ❌ ไม่ผ่าน มี Defect 
 
          👉3. สามารถ Request Send SMS (Day End) ได้ถูกต้อง
   Day End: Gen Target SMS/Notification – ระบบสามารถทำการตรวจสอบและ ส่ง Email Remind ได้ถูกต้อง ในวันถัดไป ❌ ไม่ผ่าน มี Defect 
   ถ้าทำการ Confirm ระบบสามารถทำการ Gen Target SMS/Notification และสามารถทำการส่ง SMS/Notification และส่ง Email Confirm ได้ถูกต้อง ❌ ไม่ผ่าน มี Defect 
   ถ้าทำการ Cancel ระบบสามารถยกเลิก และไม่ทำการ Gen Target SMS/Notification ได้ถูกต้อง ❌ ไม่ผ่าน มี Defect 
 
F-0007 
     🚩ตรวจสอบหน้าจอ Manage Umay+ Web (SMS on Web) : Inquiry SMS/Target – สามารถทำการแก้ไขให้ใช้ข้อมูลที่ Enterprise DB แทนการใช้ข้อมูลที่ AS400 ได้ถูกต้อง ❌ ไม่ผ่าน มี Defect  
F-0008 
     🚩ตรวจสอบหน้าจอ Manage Umay+ Web (SMS on Web) : Confirm SMS(Verify & Confirm) (Day End) - ทำการแก้ไขให้ใช้ข้อมูลที่ Enterprise DB แทนการเรียกใช้ข้อมูลที่ AS400 โดยมีรายละเอียดดังนี้ (กรณีไม่ใช่ Realtime)
          👉สามารถกด Search แสดงข้อมูลที่มีการ Request ได้ถูกต้อง ❌ ไม่ผ่าน มี Defect
          👉คลิกเลือกรายการ Request ที่ต้องการ หน้าจอสามารถแสดงข้อมูลการ Request  ❌ ไม่ผ่าน มี Defect
          👉กดปุ่ม Confirm SMS สามารถ Confirm การส่ง SMS ได้ถูกต้อง ❌ ไม่ผ่าน มี Defect 
          👉กดปุ่ม Cancel สามารถยกเลิกการส่ง SMS ได้ถูกต้อง ❌ ไม่ผ่าน มี Defect 
 

🌻🌻Telesales system🌻🌻        ❌ ยังไม่ได้ส่งเข้า UAT
F-0002 
     🚩ตรวจสอบหน้าจอ Telesales : Allocate Port(Campaign)
     🚩ตรวจสอบตัวเลือก Campaign เฉพาะที่ Campaign Type = SPC (Special Campaign) Benefit = RR, SW, UP สามารถใช้ข้อมูลที่ Enterprise DB แทนการใช้ข้อมูลที่ AS400 ได้ถูกต้อง
     🚩ตรวจสอบตัวเลือกข้อมูลสาขา สามารถใช้ข้อมูลที่ Enterprise DB แทนการใช้ข้อมูลที่ AS400 ได้ถูกต้อง
     🚩ตรวจสอบ Telesales by: ตัวเลือกข้อมูลสาขา สามารถใช้ข้อมูลที่ Enterprise DB แทนการใช้ข้อมูลที่ AS400 ได้ถูกต้อง
     🚩ตรวจสอบ Verify -> Data for Allocate เฉพาะที่ Campaign Type = SPC (Special Campaign) Benefit = RR, SW, UP สามารถใช้ข้อมูลที่ Enterprise DB แทนการใช้ข้อมูลที่ AS400 ได้ถูกต้อง
     🚩ตรวจสอบ Submit เพื่อ Allocate เฉพาะที่ Campaign Type = SPC (Special Campaign) Benefit = RR, SW, UP สามารถใช้ข้อมูลที่ Enterprise DB แทนการใช้ข้อมูลที่ AS400 ได้ถูกต้อง
F-0003 
     🚩ตรวจสอบหน้าจอ Telesales : Campaign
     🚩ตรวจสอบ Campaign เฉพาะที่ Campaign Type = SPC (Special Campaign) Benefit = RR, SW, UP สามารถใช้ข้อมูลที่ Enterprise DB แทนการใช้ข้อมูลที่ AS400 ได้ถูกต้อง 
     🚩ตรวจสอบ Customer Detail สามารถใช้ข้อมูลที่ Enterprise DB แทนการใช้ข้อมูลที่ AS400 ได้ถูกต้อง ตรวจสอบ กรณีลงผล Telesales ด้วย Result Code “A00001” และ Campaign Type “Special” Benefit Type “UP” สามารถ update Flag ที่ Enterprise DB เป็น AC ได้ถูกต้อง
 
F-0004 
     🚩ตรวจสอบหน้าจอ Telesales : Allocate Port Inquiry
     🚩ตรวจสอบตัวเลือก Campaign เฉพาะที่ Campaign Type = SPC (Special Campaign) Benefit = RR, SW, UP และตัวเลือกข้อมูลสาขา สามารถใช้ข้อมูลที่ Enterprise DB แทนการใช้ข้อมูลที่ AS400 ได้ถูกต้อง
F-0005 
     🚩ตรวจสอบ Day End: Telesales Delete Expire Allocate
     🚩ตรวจสอบการลบข้อมูลที่ Expire ออกจาก CSDB00_ALLOCATE โดยตรวจข้อมูล Customer Campaign เฉพาะที่ Campaign Type = SPC (Special Campaign) Benefit = RR, SW, UP ที่ Expire จาก Enterprise DB

🌻🌻QlikView🌻🌻 ทดสอบ✅ผ่านแล้ว 100% เฉพาะการตรวจสอบการดึงข้อมูลจาก Enterprise DB
F-0010 
     🚩ตรวจสอบ หน้าจอ QlikView: Tab-Gen Data 
          👉ทำการแก้ไข B00 เฉพาะที่ Campaign Type = SPC (Special Campaign) Benefit = RR, SW, UP ให้ใช้ข้อมูลที่ Enterprise DB แทนการเรียกใช้ข้อมูลที่ AS400✅
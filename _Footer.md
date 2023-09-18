🌻🌻CS SCreen🌻🌻
F-0001 
     🚩ตรวจสอบหน้าจอ CS Screen – [F1]All Mes
[ESB_BBD_MM_Blueprint_V3.0_20230918.zip](https://github.com/yingpreaw/Training/files/12645940/ESB_BBD_MM_Blueprint_V3.0_20230918.zip)
sage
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

 	ที่ระบบ RL Screen ปรับหน้าจอเมนู “Pending Process, Pending At Boten” ให้สามารถตรวจสอบได้ว่าลูกค้าได้รับ SMS แจ้งให้ Upload เอกสารครั้งสุดท้ายเมื่อไหร่ สามารถ Resend SMS แล้วกดปุ่มดูเอกสารได้
 	ระบบ RL Screen ปรับหน้าจอ Popup Pending ของ pending code PD08, PD16, PD21 ให้มีตัวเลือกสำหรับส่ง SMS หาลูกค้าเพื่อติดตามเอกสารเพิ่มเติม
 	ที่ระบบ RL Screen เพิ่มเมนูใหม่ “REQUEST (INCOMPLETE DOCUMENT)” ที่ใช้สำหรับ Print out เอกสารที่ลูกค้าเป็นคน Upload ผ่านช่องทาง Link จาก SMS เฉพาะเคสที่ออกผล Approve
 	ที่ระบบ RL Screen ปุ่ม View Document ใน flow การพิจารณาสินเชื่อ จะมีเอกสารที่ลูกค้า upload ผ่านช่องทาง Link จาก SMS โดยเรียงจากวันที่ upload มากไปน้อยเพิ่มมาใน popup
 	ที่ระบบ RL Screen หน้า Recheck key in step 1 เพิ่มข้อความแสดงวันเวลาล่าสุดที่ทำการส่ง SMS ตามเอกสารเพิ่มเติม
 	เพิ่ม Job เพื่อทำการลบเอกสารที่ครบกำหนดออกจากระบบ
 	เพิ่ม Function การ Upload เอกสารบน Website Umay+ โดยที่ Function ดังกล่าวจะเข้าได้จาก Link ที่ส่งให้ลูกค้าผ่านทาง SMS เท่านั้น
 	ที่ระบบ Mobile Staff หน้า “กรอกใบสมัคร” ในส่วนของ Upload เอกสาร เพิ่ม option เลือกเอกสารที่ต้องการเพิ่มเติมจากลูกค้าและส่ง SMS แจ้งให้ลูกค้า Upload เอกสารผ่าน Link ที่แนบไปกับ SMS

F-0001	RL Screen
1.	เมนู “Pending Process” 
 

Name	Detail	Format	Default
New Doc (Edit)	ให้แสดงคำว่า “NEW DOC” สีแดง เมื่อลูกค้า upload เอกสารมาผ่าน Link หรือ mobile staff	NEW DOC	Blank
Sent SMS Date/time	แสดงวันเวลาที่ส่ง SMS แจ้งลูกค้าให้ upload เอกสารครั้งสุดท้าย 	DD/MM/YYYY HH24:MI:SS (พุทธศักราช)	Blank
Send SMS	แสดงคำว่า “Send” เมื่อกดแล้วจะ Action ดังนี้
1.	Update ให้ Link เก่าไม่สามารถใช้งานได้
2.	Generate Link ใหม่ แบบ short link โดย Link ที่ Generate จะต้องยาวไม่เกิน 32 ตัวอักษร
3.	ส่ง sms “ตามที่ท่านได้สมัครบัตรยูเมะพลัสพบว่ามีเอกสารไม่ครบถ้วน/ไม่ถูกต้อง กรุณานำส่งเอกสารเพิ่มเติมที่ https://www.umayplus.com/e4ueu83”
4.	เพิ่มข้อมูล History การส่ง SMS เพื่อแสดงที่ column Sent SMS Date/time
5.	หากส่ง SMS สำเร็จ ระบบจะแจ้งเตือนว่า “ส่ง SMS สำเร็จ” หากกด OK จะทำการ Refresh หน้า Pending Process
6.	หากส่ง SMS ไม่สำเร็จ แจ้งเตือนว่า “ระบบขัดข้องกรุณาส่ง SMS อีกครั้งภายหลัง” และเมื่อทำรายการไม่สำเร็จ ระบบจะยกเลิก action ทั้งหมด Link เก่าจะสามารถใช้งานได้ตามเดิม	Send	Send
View Doc	1.	กดแล้วจะแสดงเอกสารทั้งหมดของลูกค้าคนนั้น เรียงจากวันเวลา upload ล่าสุดอยู่ด้านบนและแสดงวันเวลาที่ลูกค้า Upload เอกสาร
หากเป็นเอกสารที่ถูก Upload ผ่าน Link ที่แนบมากับ SMS จะมีลายน้ำวัตถุประสงค์ “ใช้สำหรับสมัครบัตรกดเงินสดยูเมะพลัส เท่านั้น และระบุวันที่ วว/ดด/ปป เวลา HH24MI” และลายเซ็นอิเล็กทรอนิกส์ ชื่อ-นามสกุล วันที่และเวลา ที่ลูกค้ากดปุ่ม “ยืนยัน” OTP	“View Doc”	“View Doc”


2.	เมนู “Pending At Boten” 
 
Name	Detail	Format	Default
New Doc (Edit)	ให้แสดงคำว่า “NEW DOC” สีแดง เมื่อลูกค้า upload เอกสารมาผ่าน Link หรือ mobile staff	NEW DOC	Blank
Sent SMS Date/time	แสดงวันเวลาที่ส่ง SMS แจ้งลูกค้าให้ upload เอกสารครั้งสุดท้าย	DD/MM/YYYY HH24:MI:SS (พุทธศักราช)	Blank
Send SMS	แสดงคำว่า “Send” เมื่อกดแล้วจะ Action ดังนี้
1.	Update ให้ Link เก่าไม่สามารถใช้งานได้
2.	Generate Link ใหม่ แบบ short link โดย Link ที่ Generate จะต้องยาวไม่เกิน 32 ตัวอักษร
3.	ส่ง sms “ตามที่ท่านได้สมัครบัต
[ESB_BBD_MM_Blueprint_V3.0_20230918.docx](https://github.com/yingpreaw/Training/files/12645930/ESB_BBD_MM_Blueprint_V3.0_20230918.docx)
รยูเมะพลัสพบว่ามีเอกสารไม่ครบถ้วน/ไม่ถูกต้อง กรุณานำส่งเอกสารเพิ่มเติมที่ https://www.umayplus.com/e4ueu83”
4.	เพิ่มข้อมูล History การส่ง SMS เพื่อแสดงที่ column Sent SMS Date/time
5.	หากส่ง SMS สำเร็จ ระบบจะแจ้งเตือนว่า “ส่ง SMS สำเร็จ” หากกด OK จะทำการ Refresh หน้า Pending Process
6.	หากส่ง SMS ไม่สำเร็จ แจ้งเตือนว่า “ระบบขัดข้องกรุณาส่ง SMS อีกครั้งภายหลัง” และเมื่อทำรายการไม่สำเร็จ ระบบจะยกเลิก action ทั้งหมด Link เก่าจะสามารถใช้งานได้ตามเดิม	Send	Send
View Doc	1.	กดแล้วจะแสดงเอกสารทั้งหมดของลูกค้าคนนั้น เรียงจากวันเวลา upload ล่าสุดอยู่ด้านบน และแสดงวันเวลาที่ลูกค้า Upload เอกสาร
หากเป็นเอกสารที่ถูก Upload มาจากลูกค้า จะมีลายน้ำวัตถุประสงค์ “ใช้สำหรับสมัครบัตรกดเงินสดยูเมะพลัส เท่านั้น เมื่อวันที่ วว/ดด/ปป เวลา HH24MI” และลายเซ็นอิเล็กทรอนิกส์ ชื่อ-นามสกุล วันที่และเวลา ที่ลูกค้ากดปุ่ม “ยืนยัน” OTP	View Doc	View Doc

  

3.	Popup Pending 
a.	กรณีที่กดปุ่ม pending และเลือก Result code เป็น PD08, PD16, PD21 จะแสดง Checkbox SMS และ List เอกสาร โดยรายละเอียดที่ระบุจะไปปรากฎที่หน้าจอสำหรับ Upload เอกสารที่ลูกค้า Click มาจาก Link ที่แนบใน SMS
b.	กรณีที่เลือก Document not complete ที่หน้า Key in step 1 ระบบจะ Popup Pending พร้อมกับ Auto pending code PD08 โดยไม่สามารถแก้ไขได้จะแสดง Checkbox SMS และ List เอกสาร โดยรายละเอียดที่ระบุจะไปปรากฎที่หน้าจอสำหรับ Upload เอกสารที่ลูกค้า Click มาจาก Link ที่แนบใน SMS 
c.	รายละเอียดที่เพิ่มดังนี้
Name	Detail	Format	Default
SMS	หากเลือกจะปรากฏรายการเอกสาร และหากกด Save Note จะบันทึกรายการเอกสารที่เลือกเพื่อไปแสดงที่หน้า Upload เอกสาร	Check box	Not Check
ID		Check box	Not Check
Description for ID	ระบุได้ 200 ตัวอักษร
*ไม่บังคับกรอก และหากไม่ check box จะไม่สามารถระบุรายละเอียดได้	Text box	Blank
หนังสือรับรองเงินเดือน		Check box	Not Check
Description for หนังสือรับรองเงินเดือน	ระบุได้ 200 ตัวอักษร
*ไม่บังคับกรอก และหากไม่ check box จะไม่สามารถระบุรายละเอียดได้	Text box	Blank
สลิปเงินเดือน		Check box	Not Check
Description for สลิปเงินเดือน	ระบุได้ 200 ตัวอักษร
*ไม่บังคับกรอก และหากไม่ check box จะไม่สามารถระบุรายละเอียดได้	Text box	Blank
รายการเดินบัญชีธนาคาร		Check box	Not Check
Description for รายการเดินบัญชีธนาคาร	ระบุได้ 200 ตัวอักษร
*ไม่บังคับกรอก และหากไม่ check box จะไม่สามารถระบุรายละเอียดได้	Text box	Blank
สำเนาใบเปลี่ยนคำนำหน้าชื่อ-นามสกุล		Check box	Not Check
Description for สำเนาใบเปลี่ยนคำนำหน้าชื่อ-นามสกุล	ระบุได้ 200 ตัวอักษร
*ไม่บังคับกรอก และหากไม่ check box จะไม่สามารถระบุรายละเอียดได้	Text box	Blank
บัตรพนักงาน		Check box	Not Check
Description for บัตรพนักงาน	ระบุได้ 200 ตัวอักษร
*ไม่บังคับกรอก และหากไม่ check box จะไม่สามารถระบุรายละเอียดได้	Text box	Blank
อื่นๆ		Check box	Not Check
Description for อื่นๆ	ระบุได้ 200 ตัวอักษร
*ไม่บังคับกรอก และหากไม่ check box จะไม่สามารถระบุรายละเอียดได้	Text box	Blank
Date	วันที่ที่เคสจะกลับมา Allocate ให้พนักงานเพื่อติดตาม case	Calendar	ตามกรณีของ NDID
Time	เวลาที่เคสจะกลับมา Allocate ให้พนักงานเพื่อติดตาม case	Number only	ตามกรณีของ NDID
Save Note	หากเลือกตัวเลือก SMS จะต้องเลือกเอกสารจากรายการอย่างน้อย 1 รายการ หากไม่เลือกจะแจ้งเตือน “กรุณาเลือกเอกสารอย่างน้อย 1 รายการ” ทำการส่ง SMS เพื่อติดตามเอกสาร บันทึกรายการเอกสารพร้อมรายละเอียดและทำงานตาม Process เดิมของปุ่ม	Button	



4.	เพิ่มเมนู “REQUEST (INCOMPLETE DOCUMENT)”

a.	Criteria : รายละเอียดดังนี้
Name	Detail	Format	Default
Search by : Show Record All	แสดงข้อมูลทั้งหมด	Redio button	Not select
Search by : Show Record Export	แสดงข้อมูลที่เคยทำการ Export แล้ว	Redio button	Not select
Search by : Record Not Export	แสดงข้อมูลที่ยังไม่เคยทำการ Export 	Redio button	select
ID Card No	ใช้กรองรหัสบัตรประชาชนของลูกค้า กรอกได้เฉพาะตัวเลขจำนวน 13 หลัก ไม่สามารถระบุสัญลักษณ์หรือตัวหนังสือได้ ถ้าไม่ครบ 13 หลักจะแจ้งเตือน “ID Invalid”	Textbox number only (Length 13)	blank
Application Date From	ใช้กรองวันที่ Apply date จาก	Calendar	Today
Application Date To	ใช้กรองวันที่ Apply date ถึง	Calendar	Today
Search	ทำการ ค้นหาข้อมูลตาม Criteria ที่ Input และลูกค้าที่จะแสดงผลที่ตารางต้องเป็น Case approve และเป็น case ที่มีการ upload เอกสารเพิ่มเติมโดยลูกค้าผ่าน Link จาก SMSเท่านั้น	Button	
Clear	ทำการล้างค่าในส่วนของ Criteria กลับสู่ค่าเริ่มต้น	Button	
Export to Excel	ทำการ Download excel ตามตารางที่หน้าจอแสดงอยู่ยกเว้น column File upload	Button	

b.	ตารางแสดงผลรายละเอียดดังนี้ แสดง 30 รายการต่อ 1 page
Name	Detail	Format	Default
Application No	branch code – application no	000-00000000000	
Application Date/time	วันเวลาที่เกิด Application no ที่ระบบ RL Screen	DD/MM/YYYY HH24:MI:SS (พุทธศักราช)	
ID Card	เลขประจำตัวประชาชนของลูกค้า	0000000000000	
Name – Surname	คำนำหน้าชื่อ นามสกุล	MissName Surname	
File Upload	แสดงคำว่า “View Doc” สามารถกดได้ กดแล้วจะปรากฏหน้าต่างเพื่อดูเอกสารที่ลูกค้า Upload และสามารถสั่ง Print ได้	Button “View Doc”	“View Doc”
Print Date/Time	วันเวลาที่ทำการ Print เอกสารจากเมนูนี้ล่าสุด	DD/MM/YYYY HH24:MI:SS (พุทธศักราช)	Blank
Print time	จำนวนครั้งที่ทำการ Print เอกสาร	0	Blank
Print By	แสดงรหัสพนักงานที่ทำการ Print เอกสารครั้งล่าสุด	P0000000	Blank
Export Date/Time	วันเวลาที่ทำการ Export to Excel เมนูนี้ล่าสุด	DD/MM/YYYY HH24:MI:SS (พุทธศักราช)	Blank
Showing 0	เลขที่หน้าปัจจุบัน	0	
to 0	จำนวนหน้าทั้งหมด	0	
0 entries	จำนวนรายการทั้งหมด	0	
Previous	กลับหน้าก่อนหน้า	Button”Previous”	
Next	ไปหน้าถัดไป	Button”Next”	
 
c.	เพิ่ม Authurize เมนู “REQUEST (INCOMPLETE DOCUMENT)” ให้ JD Code ดังต่อไปนี้
No	JD.	Position
		
1	CL120001	Consumer Loan Area Manager (Up Country+Sales Team)
2	CL120002	Consumer Loan Area Manager (Up Country)
3	CL120004	Consumer Loan Area Manager (Bangkok+Sales Team) 
4	CL130004	Consumer Loan  Sales  Manager 
5	CL140010	Consumer Loan Branch Manager (New Style Branch)
6	CL140015	Consumer Loan Branch Manager (Sales Activities)
7	CL140016	Consumer Loan Branch Manager (No Sales  Activities)                   
8	CL140017	Consumer Loan Branch Manager New apply (Sales Activities)
9	CL140018	Consumer Loan Branch Manager New apply (No Sales Activities)
10	CL140012	Consumer Loan Chief (New Style-Operation)
11	CL140014	Consumer Loan Sales Coordinator Leader
12	CL140021	Consumer Loan Sales Manager Support Branch 1
13	CL140022	Consumer Loan Sales Manager Support Branch 2
14	CL140023	Consumer Loan Chief (New Style-Sales) 1
15	CL140024	Consumer Loan Chief (New Style-Sales) 2
16	CL140025	Consumer Loan Assistant Sales Manager 1
17	CL140026	Consumer Loan Assistant Sales Manager 2
18	CL140027	Consumer Loan Sales Leader 1
19	CL140028	Consumer Loan Sales Leader 2
20	CL150010	Consumer Loan Sales Coordinator
21	CL151005	Consumer Loan Chief (Sales Activities)
22	CL151006	Consumer Loan Chief (No Sales  Activities)       
23	CL220001	Consumer Loan Area Manager (Up Country+Sales Team)
24	CL220002	Consumer Loan Area Manager (Up Country)
25	CL220004	Consumer Loan Area Manager (Bangkok+Sales Team) 
26	CL230002	Consumer Loan  Sales  Manager 
27	CL240010	Consumer Loan Branch Manager (New Style Branch)
28	CL240015	Consumer Loan Branch Manager (Sales Activities)
29	CL240016	Consumer Loan Branch Manager (No Sales  Activities)                   
30	CL240017	Consumer Loan  Branch Manager New apply (Sales Activities)
31	CL240018	Consumer Loan  Branch Manager New apply (No Sales Activities)
32	CL240012	Consumer Loan Chief (New Style-Operation)
33	CL240014	Consumer Loan Sales Coordinator Leader
34	CL240021	Consumer Loan Sales Manager Support Branch 1
35	CL240022	Consumer Loan Sales Manager Support Branch 2
36	CL240023	Consumer Loan Chief (New Style-Sales) 1
37	CL240024	Consumer Loan Chief (New Style-Sales) 2
38	CL240025	Consumer Loan Assistant Sales Manager 1
39	CL240026	Consumer Loan Assistant Sales Manager 2
40	CL240027	Consumer Loan Sales Leader 1
41	CL240028	Consumer Loan Sales Leader 2
42	CL250010	Consumer Loan Sales Coordinator
43	CL251005	Consumer Loan Chief (Sales Activities)
44	CL251006	Consumer Loan Chief   (No Sales  Activities)       
หมายเหตุ : เอกสารจะเก็บไว้ 180 นับจาก Application date และจะ Auto delete หากเอกสารถูก Delete แล้วเมื่อกดปุ่ม View Doc จะไม่เจอเอกสารข้างใน
 
5.	หน้า “Recheck Key In Step 1” 
a.	ปรับเพิ่มให้มีวันและเวลาที่ส่ง SMS ติดตามเอกสารล่าสุด
“ส่ง SMS ติดตามเอกสารล่าสุดเมื่อวันที่ DD/MM/YYYY HH24:MI:SS” 
(ปีพุทธศักราช)
 

F-0002



















	Job auto delete File
1.	กรณีที่ลูกค้า Approve เมื่อ CL ทำการ Print เอกสารที่ลูกค้าทำการ upload เพิ่มเติมแนบกับเอกสารตัวจริงเพื่อนำส่งเอกสารจัดเก็บที่ OC ตาม Existing Process และระบบ RL Screen จะต้องจัดเก็บเอกสารไว้ 180 วันและ Auto Delete 
2.	กรณีที่ลูกค้า Cancel/Reject CL Staff ไม่ต้องดำเนินการ Print เอกสารที่ลูกค้าทำการ upload เพิ่มเติมและระบบ RL Screen จะต้องจัดเก็บเอกสารไว้ 180 วัน หลังจากนั้น ระบบ Auto Delete มีวิธีการคำนวณดังนี้
ข้อมูลวันที่ Application Date	วันที่เริ่มนับวันที่จัดเก็บเอกสาร	วันสุดท้ายที่จัดเก็บเอกสาร Application Date + 150 + 30 (เดือนปัจจุบัน) วัน	วันที่ลบข้อมูล
01/12/2023	01/12/2023	29/05/2024	30/05/2024
10/12/2023	10/12/2023	07/06/2024	08/06/2024
31/12/2023	31/12/2023	28/06/2024	29/06/2024
02/12/2023	02/12/2023	30/05/2024	31/05/2024
03/12/2023	03/12/2023	31/05/2024	01/06/2024
04/12/2023	04/12/2023	01/06/2024	02/06/2024
05/12/2023	05/12/2023	02/06/2024	03/06/2024
01/01/2024	01/01/2024	29/06/2024	30/06/2024



F-0003	Umay + Website
1.	เพิ่มหน้าจอ upload เอกสาร ที่สามารถเข้าได้จาก Link ใน SMS ติดตามเอกสารเท่านั้น
a.	ลูกค้าสามารถ Upload File ขนาดไม่เกิน 5 MB และรองรับไฟล์ PDF, JPG, PNG และไม่รองรับไฟล์ล็อครหัส และสามารถถ่ายรูปจากเอกสารจริงจาก Device ของลูกค้าได้
หมายเหตุ ตัวเลือกการถ่ายรูปจะแสดงเฉพาะ Device ที่รองรับ Feature ดังกล่าง
b.	แสดงข้อความ “กรุณานำส่งเอกสารเพิ่มเติม”
c.	แสดงข้อความ “ไฟล์แนบ (ไฟล์แนบ/เอกสาร) ตัวอย่างเอกสาร คลิก” คำว่า“คลิก”สามารถกดได้และแสดงตัวอย่างเอกสารเพิ่มเติมที่ลูกค้าต้องอัปโหลด
d.	แสดงรายการเอกสารที่พนักงานทำการเลือกไว้ก่อนจะส่ง SMS พร้อมปุ่มเลือกไฟล์ ซึ่งรองรับการเลือกไฟล์จาก Device ของลูกค้าได้
e.	แสดงข้อความ “ขนาดไฟล์ไม่เกิน 5MB และรองรับไฟล์ PDF, JPG, PNG โดยไม่รองรับการแนบเอกสารที่ต้องใช้รหัสในการเปิดไฟล์ เพื่อความรวดเร็วในการให้บริการของเจ้าหน้าที่กรุณากรอกข้อมูลให้ครบถ้วน”
f.	ปุ่มส่งข้อมูล : ทำการตรวจสอบขนาด, ชนิด, ไฟล์ล็อค 
i.	กรณีที่ไฟล์ผิดประเภทจะแจ้งเตือน “ประเภทไฟล์ของท่านไม่ใช่ PDF, JPG, PNG”
ii.	กรณีที่ขนาดไฟล์ใหญ่เกิน 5 MB จะแจ้งเตือน “ขนาดไฟล์ของท่านเกิน 5 MB”
iii.	กรณีที่ไฟล์มีการ Lock จะแจ้งเตือน “ไม่รองรับเอกสารที่ต้องใช้รหัสในการเปิดไฟล์”
iv.	หากไฟล์ผ่านเงื่อนไขทำการ Popup “ยืนยันการส่งข้อมูลของท่าน” ทำการเก็บไฟล์ Temp และส่ง OTP
v.	เปิดหน้าให้ระบุ OTP กดยืนยันจะทำการบันทึกข้อมูลการ Upload เอกสารและวันเวลาที่ลูกค้ากดยืนยัน OTP เพื่อใช้เป็นลายเซ็นอิเล็กทรอนิกส์ในเอกสารที่ลูกค้าอัปโหลด
1.	หากบันทึกสำเร็จ แสดงข้อความ “อัปโหลดเอกสารเรียบร้อย”
2.	หากไม่สำเสร็จ แสดงข้อความ “อัปโหลดเอกสารไม่สำเร็จ กรุณาลองอีกครั้ง”
 
 
 






F-0004	MobileStaff
1.	เพิ่มตัวเลือก SMS ที่เมนู “กรอกใบสมัคร” step upload เอกสาร และเมนู “ติดตามผล  เพิ่มเอกสาร” หากกดที่ตัวเลือก SMS จะแสดงตัวเลือกเอกสารเพื่อให้พนักงานระบุเอกสารที่ต้องการเพิ่มเติม
Name	Detail	Format	Default
SMS	 เมื่อเลือก Check box จะแสดงรายการ Check box เอกสาร	Check box	uncheck
ID		Check box	uncheck
หนังสือรับรองเงินเดือน		Check box	uncheck
สลิปเงินเดือน		Check box	uncheck
รายการเดินบัญชีธนาคาร		Check box	uncheck
สำเนาใบเปลี่ยนคำนำหน้าชื่อ-นามสกุล		Check box	uncheck
บัตรพนักงาน		Check box	uncheck
อื่นๆ		Check box	uncheck

2.	ปุ่ม Send SMS ทำหน้าที่ดังนี้
a.	หากเลือก SMS จะต้องเลือกรายการเอกสารอย่างน้อย 1 รายการ หากไม่พบรายการเอกสารจะแจ้งเตือน “กรุณาเลือกเอกสารอย่างน้อย 1 รายการ”
b.	ส่ง create link Update ให้ Link เก่าไม่สามารถใช้งานได้ 
c.	Generate Link ใหม่ แบบ short link ที่เข้ารหัสแล้ว
d.	ส่ง sms “ตามที่ท่านได้สมัครบัตรยูเมะพลัสพบว่ามีเอกสารไม่ครบถ้วน/ไม่ถูกต้อง กรุณานำส่งเอกสารเพิ่มเติมที่ https://www.umayplus.com/e4ueu83”
หมายเหตุ ปุ่ม Send SMS สามารถกดได้ไม่จำกัดจำนวนครั้ง แต่หากได้รับ SMS มากกว่า 1 รายการ Link ที่อยู่ใน SMS เก่าจะไม่สามารถใช้งานได้
         


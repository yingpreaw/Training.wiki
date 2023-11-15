











==Tablet==
DF-0077
DF-0117
DF-0120
DF-0146
DF-0043
DF-0050
DF-0064
DF-0094
DF-0100
DF-0102

==RL Screen==
DF-0071
DF-0072
DF-0074
DF-0075
DF-0091
DF-0150
DF-0114
DF-0116
DF-0136
DF-0113

==CS SCreen==
DF-0078
DF-0125































































































































DF-0013	| เมื่อเลือก Branch แล้ว ใน Drop down list "Sales Agent Code" ต้องแสดงเฉพาะของ Branch ที่เลือก
DF-0076	|สอบถาม BP แบบจำลองเครดิตตรง สาขา จะเป็น RL932 ซึ่งจะไม่ตรงกับ Branch contract  ที่ถูกต้อง ควรจะเป็นอย่างไรค่ะ BP : จะต้องแสดง Branch App ที่สมัคร
DF-0087	|001 66660000437 เคส Digital ใบสมัครเป็นรูปแบบ smart entry แต่ข้อมูล ไม่ link ไปที่ RL รบกวนตรวจสอบ
DF-0121	|ใน Consent Credit model ช่อง สาขา จะต้องเป็น Branch ที่ลูกค้าสมัคร (ตามที่ user เลือก ตอน log in)
DF-0126	|Key 7/11/2566 17:33:30 ID: 2480417145899 / (มี Sales Agent Code, ไม่มี Activity No) ไม่มีผล Bureau / ไม่พบเคสในเมนู CHANGE PRIORITY (RL Screen) 
DF-0129	|เคส ที่ Fix ผล NCB ""No NCB Data"" ทำการ Key จาก Tablet ตรวจสอบ ไม่มี Bureau Result  / ไม่พบใน Report Result Bureau / ไม่พบใน RL Screen System *** หมายเหตุ *** ทดสอบ Key in step 1 ต้อง Check Bureau ผลเป็น ""Not Found"" และ เคสเข้า RL Screen ตามปกติ
DF-0130	|PDF file ลง Ship to address ไม่ถูกต้อง
DF-0131	|PDF file ใบสมัคร ไม่ติ้ก first loan
DF-0134	|แบบฟอร์ม สถานที่ส่งเอกสารและของสมนาคุณ (Premium) ติ๊กมาสองช่อง ซึ่งจริงๆต้องอย่างใดอย่างหนึ่ง รบกวนตรวจสอบ
DF-0139	|ทำเคสผ่าน Tablet ลงผล KYC ตรวจสอบใบหน้า = N / เมื่อถึงขั้นตอนสุดท้าย บันทึกข้อมูลการสมัคร >> ตรวจสอบข้อมูล หน้าจอ Pop Up ฟ้อง ""ตรวจสอบข้อมูล ระบบเกิดข้อผิดพลาดกรุณาลองใหม่อีกครั้ง หรือติดต่อ IT Service. An error occurred while updating the entrier. See the inner exception for details. ไม่จบ Flow + ตรวจสอบ Application No ในระบบ (AS400, CS Screen) พบ App 3 app no.
DF-0140	|ID 1670100116691 สมัคร Tablet จนถึงขั้นตอน ตรวจสอบข้อมูล หน้าจอมี Pop up "" ขออภัยค่ะ ไม่สามารถสมัครได้ เนื่องจากใบสมัครอยู่ระหว่างการพิจารณาค่ะ""  ฟ้องข้อความผิด เนื่องจากตรวจสอบไม่พบ App pending / เคสไม่ผ่าน Criteria ภายในต้องเคสจนจบ Flow และ ระบบส่ง SMS Auto Reject"
DF-0141	|การเรียงลำดับเอกสาร ไม่ถูกต้อง ID: 1378551328510 การเลียง file เอกสาร ไม่ถูกต้อง คือ ทำการถ่ายรูปเรียงลำดับตามประเภทเอกสาร ไล่ลำดับ (ตัวเลขตามรูป) แต่กด View Doc แล้วเอกสารไม่เรียง/เรียงสลับกัน"
DF-0142	|เคสสมัครผ่าน Tablet คำนำหน้า นางสาว แต่ RL Screen / AS400 ไม่แสดงคำนำหน้า
DF-0143	|Inquiry Reject Letter ปัญหา 1. ไม่แสดงข้อมูล Ship to  2. User Reject By เป็น user กลาง กรณีนี้ ไม่มี Auto Reject ระบบไม่บันทึก Sales Agent Code จะต้องตามกับพนักงานอย่างไร
DF-0144	|ID ลงท้ายด้วย 5 / Reject IL3 (1857789432665 / ) ปัญา  1. ไม่แสดงใน Report Inquiry Reject Letter IL3/BL3 2. ไม่มี Auto Note Time line (CS Screen System)
DF-0145	|ID 1276410840795 ไม่มีผล Bureau
DF-0147	|View Customer กรณี Auto Reject IL36/BL3 ไม่แสดงข้อมูล Ship to
DF-0148	|App 001 66660001039 เป็นเคสอ่านจาก card reader คำนำหน้า PDF แสดงเป็น ว่าที่ ร.ต.หญิง แต่ที่ RL แสดงเป็น นางสาว รบกวนตรวจสอบ
DF-0149	|ตรวจสอบ Inquiry Reject By NCB For Send Reject Letter ไม่แสดง ship to แต่เมื่อไปดูที่  Key Address for Reject Letter.[IL3/BL3] เพื่อที่จะลองคีย์ แต่พบว่ามีข้อมูลอยู่แล้วและตรงกับ PDF iบกวนตรวจสอบ

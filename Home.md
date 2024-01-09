3. การตรวจสอบข้อมูล (IFRS9 Reconcile ระหว่าง AS400 กับ Enterprise) มีขั้นตอนดังนี้
 3.1 Count row by Status และ Compare ระหว่าง AS400 กับ Enterprise หากไม่เท่ากันให้ตรวจสอบข้อมูลทั้ง AS400 และ Enterprise ว่ามีหรือไม่  หาก Enterprise ไม่มีให้ Sync data อีกครั้ง
 3.2 รายการใดที่ Status และจำนวน Record ตรงกันให้ตรวจสอบข้อมูลทุกคอลัมน์ต้องตรงกัน  หากไม่ตรงให้ Sync data และตรวจสอบอีกที
 3.3 จากข้อ 3.2 หากไม่ตรงกันอีก  ฝั่ง Enterprise ตรวจสอบการคำนวณว่าถูกต้องหรือไม่


✅️ AS400DB01.RLOD0001.RLMS04	RL MASTER RECEIVE
✅️ AS400DB01.RLOD0001.RLMS74	RL MASTER RECEIVE WO
✅️ AS400DB01.RLOD0001.RLMS09	RL Penalty file (Penalty balance)
✅️ AS400DB01.RLOD0001.RLMS86	RL Other Expense file (Fee Balance)
✅️ AS400DB01.CSOD0001.CSMS03	Credit Line All Biz
✅️ CustomerDB01.CustomerInfo.CustomerCreditLine	CIS Master File
✅️ BusinessDB01.ContractInfo.ContractGeneral	RL Application Info (Contract Info)
✅️ BusinessDB01.ContractInfo.ContractMovement	RL Contract Info file


Update Progress
🔥F-0001	ดึงข้อมูลจาก ระบบ AS400 มา อยู่บนระบบ OA Screen	
✅️ ทดสอบผ่านแล้ว 41%	

🔥F-0002	ดึงข้อมูลลูกค้าออกมาในรูปแบบของ CSV	
✅️ ทดสอบผ่านแล้ว 100%	

🔥F-0003	เพิ่มเมนู “Export” สำหรับกลุ่มลูกค้า OD ในแถบ “Work Process” บนระบบ OA Screen	
✅️ ทดสอบผ่านแล้ว 95%	
❌ ยังไม่สามารถทำการทดสอบได้เนื่องจาก OAsystem ไม่สามารถ login test ได้

🔥F-0004	เพิ่ม “Request Type” สำหรับ OD ในเมนู “Waive Discount Process” ของแท็บ “Work Process” บนระบบ OAscreen	
❌ ยังไม่สามารถทำการทดสอบได้เนื่องจาก OAsystem ไม่สามารถ login test ได้

🔥F-0005	เพิ่มตัวเลือก Status OD ในเมนู “DayEnd Report”, “ToDay Report” ในแท็บ “Report” บนระบบ OAscreen	
❌ ไม่ได้ทำการส่ง SIT

🔥F-0006	ระบบ ต้องสามารถดู Reciept ของ กลุ่มลูกค้า OD ได้
❌ ไม่ได้ทำการส่ง SIT

🔥F-0007	เมื่อทำการ Import Note เข้ามาระบบต้องสามารถคิดค่าติดตามทวงถามได้
❌ ไม่ได้ทำการส่ง SIT

🔥F-0008	OA จะต้องสามารถ Caculator ยอดของลูกค้ากลุ่ม OD ได้	
❌  ไม่ได้ทำการส่ง SIT



Update Progress
🔥F-0001 ตรวจสอบ เพิ่มการแสดงข้อมูลที่หน้าจอ “Request Update Salary”  หลังการทำ KYC
✅️ ทดสอบผ่านแล้ว 63%
❌ ติดปัญหาดังนี้
       1. รายการ ปรับวงเงิน ผ่านหน้า Website ไม่เข้าสู่เมนู Manage Document CL ระบบ Customer Request
       2. หลังจาก Request Update Salary ที่ระบบ Customer Request หลังจาก KYC เสร็จ ระบบขึ้น Data not found ไปต่อไม่ได้

🔥F-0002  ตรวจสอบ การแสดง Pop Up SMS History ที่หน้า “Request Update Salary”
✅️ ทดสอบผ่านแล้ว 100% 
👉สอบถามเบอร์โทรศัพท์ ดึงข้อมูลจาก AS400 แบบนี้ถูกต้องหรือไม่?

🔥F-0003  ตรวจสอบ Authorized การพิมพ์เอกสารลูกค้าที่มีการUpload ผ่านLink SMS ที่หน้า Request Update Salary
✅️ ทดสอบผ่านแล้ว 70%
❌ ติดปัญหาดังนี้
       1. JD Code ไม่มีเมนู Request Update salary และ Update Salary (Interview)
       2. JD Code ไม่มีเมนู Update Salary (Interview)

🔥F-0004  ตรวจสอบ การกด Send SMS เพื่อขอเอกสารเพิ่มเติมที่หน้า “Request Update Salary” 
✅️ ทดสอบผ่านแล้ว 100% 
🔥F-0005  ตรวจสอบ เพิ่มการส่ง SMS เพื่อขอเอกสาร Update Salary เพิ่มเติม ที่หน้าจอ “Update Salary (Interview)”
✅️ ทดสอบผ่านแล้ว 100%

🔥F-0006  ตรวจสอบ เพิ่มการแสดงข้อมูล “SMS History” ที่หน้าจอ “Update Salary (Interview)”
✅️ ทดสอบผ่านแล้ว 0% 

🔥F-0007  ตรวจสอบ การแสดง Pop Up SMS History ที่หน้า “Update Salary (Interview)”
✅️ ทดสอบผ่านแล้ว 0%
 
🔥F-0008  ตรวจสอบ เพิ่มการแสดงข้อมูล “New Doc” ที่หน้าจอ “Update Salary (Interview)”
✅️ ทดสอบผ่านแล้ว 67% 

🔥F-0009 ตรวจสอบ เพิ่มการแสดงข้อมูล “Document” ที่หน้าจอ “Update Salary (Interview)”
✅️ ทดสอบผ่านแล้ว 67% 

🔥F-0010 ตรวจสอบ Authorized การพิมพ์เอกสารลูกค้าที่มีการUpload ผ่านLink SMS หน้าจอ “Update Salary (Interview)
✅️ ทดสอบผ่านแล้ว 70%
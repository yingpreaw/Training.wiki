🔥F-0001	ตรวจสอบ เพิ่มการแสดงข้อมูลที่หน้าจอ “Request Update Salary”  หลังการทำ KYC  ดังนี้		63%	
🔥F-0002 	ตรวจสอบ การแสดง Pop Up SMS History ที่หน้า “Request Update Salary”		100%	
🔥F-0003 	ตรวจสอบ Authorized การพิมพ์เอกสารลูกค้าที่มีการUpload ผ่านLink SMS ที่หน้า Request Update Salary		18%	บาง JD Codeไม่พบหน้า Request Update Salary 
🔥F-0004 	ตรวจสอบ การกด Send SMS เพื่อขอเอกสารเพิ่มเติมที่หน้า “Request Update Salary”		100%	
🔥F-0005 	ตรวจสอบ เพิ่มการส่ง SMS เพื่อขอเอกสาร Update Salary เพิ่มเติม ที่หน้าจอ “Update Salary (Interview)”		89%	ติดปัญหา Interview ไม่สามารถ Confirm ได้
🔥F-0006 	ตรวจสอบ เพิ่มการแสดงข้อมูล “SMS History” ที่หน้าจอ “Update Salary (Interview)”		100%	
🔥F-0007 	ตรวจสอบ การแสดง Pop Up SMS History ที่หน้า “Update Salary (Interview)”		0%	
🔥F-0008 	ตรวจสอบ เพิ่มการแสดงข้อมูล “New Doc” ที่หน้าจอ “Update Salary (Interview)”		67%	
🔥F-0009	ตรวจสอบ เพิ่มการแสดงข้อมูล “Document” ที่หน้าจอ “Update Salary (Interview)”		67%	
🔥F-0010	ตรวจสอบ Authorized การพิมพ์เอกสารลูกค้าที่มีการUpload ผ่านLink SMS หน้าจอ “Update Salary (Interview)		18%	บาง JD Codeไม่พบหน้า Update Salary (Interview)
🔥F-0011	ตรวจสอบ แสดงข้อมูล “New Salary” ที่หน้าจอ “Approve Update Salary”		0%	
🔥F-0012 	ตรวจสอบ การแก้ไขการบันทึกข้อมูล New TCL RCL ที่หน้าจอ “Approve Update Salary”		0%	


[ESB-UAT Scenarios Plan V1.1_R2_edit_231218.xlsx](https://github.com/yingpreaw/Training/files/13768374/ESB-UAT.Scenarios.Plan.V1.1_R2_edit_231218.xlsx)

🔥🔥F
[ESB_PMR Process.pptx](https://github.com/yingpreaw/Training/files/13768561/ESB_PMR.Process.pptx)

[ESB-UAT Scenarios Plan V1.1_R2_edit_231218.xlsx](https://github.com/yingpreaw/Training/files/13768373/ESB-UAT.Scenarios.Plan.V1.1_R2_edit_231218.xlsx)
-0001 ตรววจสอบการ Import AMLO 
-ไม่ต้อง Insert ข้อมูลลงที่ AS400
- Insert ข้อมูลลงที่ MySQL datatomson
🔥🔥F-0002 เพิ่ม API pepServiceAPI 
เป็น API สำหรับเช็คจากชื่อ นามสกุล ว่าชื่อ นามสกุลนั้นมีอยู่ในถังข้อมูล datatomson หรือไม่
[ESB-UAT Scenarios Plan V1.1_R2_edit_231218.xlsx](https://github.com/yingpreaw/Training/files/13768271/ESB-UAT.Scenarios.Plan.V1.1_R2_edit_231218.xlsx)
 แล้วทำการ Response กลับไปให้ยังระบบที่ทำการยิงมาถาม API
การตอบกลับของ API มีสองกรณีดังนี้
- isPEPs = true (เป็น PEP)
- isPEPs = false (ไม่เป็น PEP)
API จะมีการ Flag ค่า Y ลงใน Filed Name CHECK_DAILY ที่ MySQL datatomson ของชื่อ นามสกุล ที่มีการยิงมาถาม API
🔥🔥F-0003 แก้ไขการ Check ลูกค้า RL SCREEN ที่หน้า VIEW CUSTOMER/VERIFY 
🔥🔥F-0004 แก้ไขการ Check ลูกค้า IL SYSTEM ที่หน้า Judgment 
🔥🔥F-0005  เพิ่ม EXE Job Schedule Daily ทุกวันตอน 23:30  เพื่อ update ค่า CSN และ CHECK_DAILY = N
	ตรวจสอบ ข้อมูลหน้า CALL SCREEN
🔥🔥F-0006	ตรวจสอบ ข้อมูลหน้า CS SCREEN

F-0007	เพิ่ม EXE Job Schedule Daily ทุกวันตอน 23:30 เพื่อ
- เป็นการ update ค่า CSN และ CHECK_DAILY = N สำหรับลูกค้าที่มาสมัครกับ ESB ลงที่ถัง datatomson ให้ qlickview เข้ามาดึงข้อมูลไปใช้
- เมื่อทำการ Update Data เรียบร้อยให้ทำการส่ง mail ออกไปที่แจ้งให้ทาง Oper รับทราบว่าการทำงานของ Job เรียบร้อย
Flag ค่า FLG_CODE = RISK และ FLG_VALUE = RISK 2 ลงใน DB Name flagfullfill ที่ตาราง tm_flag_01 ตาม CSN ลูกค้า



🔥🔥F-0001 ตรววจสอบการ Import AMLO 
-ไม่ต้อง Insert ข้อมูลลงที่ AS400
- Insert ข้อมูลลงที่ MySQL datatomson
🔥🔥F-0002 
🔥🔥F-0003 แก้ไขการ Check ลูกค้า RL SCREEN ที่หน้า VIEW CUSTOMER/VERIFY 
🔥🔥F-0004 แก้ไขการ Check ลูกค้า IL SYSTEM ที่หน้า Judgment 
🔥🔥F-0005 เพิ่ม EXE Job Schedule Daily ทุกวันตอน 23:30  เพื่อ update ค่า CSN และ CHECK_DAILY = N 

Check List ส่ง Move Program แต่ละ Function
🔥🔥F-0001 Mobile Staff สอบถามข้อมูล ✅️ ส่งเข้า SIT แล้ว ❌ มี Defect  1 ข้อ
🔥🔥F-0002 Mobile Staff เพิ่มเอกสาร	❌ ยังไม่ส่ง SIT
🔥🔥F-0003 Mobile Staff ติดตามผล ❌ ยังไม่ส่ง SIT
🔥🔥F-0004 Change Customer Data System ❌ ยังไม่ส่ง SIT		
🔥🔥F-0005 RL Screen	❌ ยังไม่ส่ง SIT	
🔥🔥F-0006 CS Screen ❌ ยังไม่ส่ง SIT
🔥🔥F-0007 Report Reconcile ❌ ยังไม่ส่ง SIT
🔥🔥F-0008 Mobile Staff กรอกใบสมัคร ✅️ ส่งเข้า SIT 
🔥🔥F-0009- QV ❌ ยังไม่ส่ง SIT
1. PO Pretty cash (OT0013) >>เคส Absorb WHT ออก Cert ให้ผู้ถูกหักภาษี ชื่อ ที่อยู่ของผู้หัก จ่าย Pretty Case ให้พนักงาน
> 2000000369/2000000376

2. PO Pretty cash (OT0013) >>เคส ไม่ Absorb WHT ออก Cert ให้ผู้ถูกหักภาษี ชื่อ ที่อยู่ของผู้หัก จ่าย Pretty Case ให้พนักงาน
> 2000000370/2000000312

3. PO Pretty cash (OT0013) >>เคส Absorb WHT ออก Cert ให้ผู้ถูกหักภาษี ไม่ระบุชื่อ ผู้ถูกหัก ที่ PO
> 2000000371/2000000377

4. PO Pretty cash (OT0013) >>เคส ไม่ Absorb WHT ออก Cert ให้ผู้ถูกหักภาษี ไม่ระบุชื่อ ผู้ถูกหัก ที่ PO
> 2000000372/2000000378

5. PO บัตรเครดิต BBL >>เคสซื้อชื่อเป็น BBL อย่างเดียว
> 2000000374/2000000379

6. PO บัตรเครดิต BBL >>เคสซื้อชื่อ Name1 เป็น BBL / Name2 เป็นร้านค้า
> 2000000375/2000000381

TS-0001	1. ตรวจสอบเงื่อนไข Template File		
	2. ตรวจสอบการวางไฟล์ Template File 		
TS-0002	1. ตรวจสอบการ Generate Template File		
	2. ตรวจสอบการ รูปแบบ Complete File Formate Autodial Call Remind		
	3. ตรวจสอบการวางไฟล์ Complete File Formate Autodial Call Remin		
TS-0003	ตรวจสอบการ Delete Excel File 		
TS-0004	ตรวจสอบการ Delete File Formate Autodial Call Remin		
TS-0005	ตรวจสอบการส่งสายบนระบบ Call Screen		
	Ø  ระบบสามารถส่งสายบน Call Screen ได้		
	Ø  สามารถทำการ Add Note Accident ได้ 		
	Ø  เมื่อทำการ Add Note กลุ่ม Person Code : CU, FE, FM, FR, HW, MA, NO, RE, SO ระบบจะต้อง ไม่ คิดค่าทวงถาม		
			
			
			
TS-0006	ตรวจสอบข้อมูลบนระบบ AS400 ในส่วนที่เกี่ยวข้องกับการเรียกเก็บค่า Penalty		
	เมนูการตรวจสอบ		
	Ø  ตรวจหน้าจอ AS400 >RLI016 > Opt3:Penalty Next Charging 		
	รายละเอียดที่ต้องตรวจสอบ มีดังนี้		
	Ø  ไม่แสดงค่า Penalty Amount ใน Receive Details > Penalty Next Charging	


🔥🔥ITIPUAT1🔥🔥 7 คน
เกตุ
เจ
[Test case asset.xlsx](https://github.com/yingpreaw/Training/files/13712315/Test.case.asset.xlsx)

นัท 
[Test Case TFRS16.xlsx](https://github.com/yingpreaw/Training/files/13712314/Test.Case.TFRS16.xlsx)

น้ำตาล
บัต
หมู
เอิร์ธ
🔥🔥ITIPUAT2🔥🔥 8 คน
กิจ
ใบปอ
มิว
เมย์
โหน่ง
เอิร์ธ
แอม
แอ๊ว
🔥🔥ITIPUAT3🔥🔥 7 คน
เก๋
แก๊ป
จุ้ย
แพรว
มิ้ง
มิ้งค์
เรียว
🔥🔥ITIPUAT4🔥🔥 8 คน
กวาง
กอล์ฟ
แนน
บิ๊กเอ็ม
ฝน
อัยย์น่า
อาย
เอ๊ะ

Functional No	Description		
F-0001	ตรวจสอบการแสดงผล Menu สอบถามข้อมูลและกรอกใบสมัคร ที่ทำการปรับปรุงบน Mobile Application Staff ดังนี้		
	1.     ตรวจสอบการแสดงผลของปุ่ม “สมัครบัตร” ในหน้าจอสถานะลูกค้า		
	2.     ตรวจสอบเมื่อกดที่ปุ่ม “สมัครบัตร” แล้ว ระบบจะนำไปสู่หน้าจอ “กรอกใบสมัคร” และ Auto Fill ข้อมูลที่หน้า “กรอกใบสมัคร” เฉพาะกรณีที่มีการอ่านบัตรจากหน้าสถานะลูกค้า		
	-       ID no		
	-       First name (ชื่อภาษาไทย)		
	-       Surname (นามสกุลภาษาไทย)		
	-       Birth date		
	-       Id Card Expiry date		
	3.     ตรวจสอบเมื่อกดที่ปุ่ม “บันทึกข้อมูลเอกสาร” แล้ว ระบบจะแสดง Popup สำหรับยืนยันการ Merge card 		
	โดยมีเงื่อนไขของ Popup ดังนี้		
	-       กรณีกดที่ปุ่ม “ยืนยัน” ระบบจะแสดง Popup “ทำรายการสำเร็จ” แล้วจึงแสดงหน้า ถ่ายรูปส่งเอกสาร”		
	-       กรณีกดที่ปุ่ม “กลับ” ระบบจะ Redirect ไปสู่หน้า “กรอกใบสมัคร” 		
			
F-0002	ตรวจสอบการเพิ่มฟังก์ชัน Preview all document บนหน้า “เพิ่มเอกสาร” 		
	-       เมื่อกดปุ่ม “บันทึกข้อมูลเอกสาร” ระบบจะแสดงหน้า Preview all ภาพเอกสารทั้งหมดที่พนักงานถ่าย และอัปโหลดไว้ที่ฟิลด์เอกสาร โดยเรียงจาก ก่อน ไป หลัง โดยเรียงลำดับดังนี้		
	·         Form-CL-058		
	·         Form MGM 		
	·         ใบสมัคร Online		
	·         Consent NCB		
	·         ID		
	·         Consent A4		
	·         Credit Model		
	·         สลิปหรือหนังสือรับรองเงินเดือน		
	·         เอกสารแสดงรายได้		
	·         เอกสารแสดงรายได้		
	·         เอกสารแสดงรายได้		
	·         Consent Auto pay 		
	·         Consent Auto pay		
	·         หน้า Bookbank		
	-       สามารถ Swipe ขวาซ้าย เพื่อเปลี่ยนหน้าเอกสารได้		
	-       เมื่อกดปุ่ม Back ระบบจะกลับไปยังหน้า “เพิ่มเอกสาร” โดยเอกสารที่ถ่ายภาพไว้ยังคงแสดงอยู่ตามเดิม 		
	-       เมื่อกดปุ่ม Next ระบบจะแสดง Pop up ยืนยันการตรวจสอบเครดิตบูโร 		
	-       ปุ่ม Next จะยังไม่สามารถกดได้ หาก Swipe ไปไม่ถึงหน้าสุดท้าย 		
F-0003	ตรวจสอบการแสดงผล NCB Status ของลูกค้า ที่ Menu “ติดตามผล” >> Submenu “สถานะลูกค้า” เมื่อ Inquiry case ด้วยการกรอก ID No. หรือ เลือก วัน/เดือน/พ.ศ. ของเคสลูกค้าบน Mobile Application for Staff”  		
	ตรวจสอบส่วนของหน้าจอ Menu “ติดตามผล” >> Submenu “สถานะลูกค้า” หลังกดเพื่อดูรายละเอียดย่อยของลูกค้า		
			
	โดยเงื่อนไขการแสดงผลของ NCB Status แต่ละสถานะ ระบบจะแสดง Status ล่าสุดเสมอ 		
	และมีสถานะทั้งหมดที่แสดง มีดังนี้		
	·         แสดง “-” กรณี ยังไม่ได้ตรวจสอบเครดิตบูโร		
	·         แสดง “Pass” กรณีผ่านเงื่อนไขเครดิตบูโร		
	·         แสดง “Not found” กรณีตรวจสอบไม่พบเครดิต		
	·         แสดง “Cannot check” กรณีไม่สามารถตรวจสอบเครดิตบูโรได้ 		
	*อาจจะเกิดจากความผิดพลาดของระบบ ต้องดำเนินการตรวจสอบอีกครั้ง		
	·         แสดง “IL3” กรณีลูกค้ามีประวัติการผ่อนชาระไม่ดีจากสถาบันการเงินอื่น ๆ เช่น ธนาคาร, สถาบันการเงิน (NCB)		
	·         แสดง “BL3” กรณี Black list เนื่องจากไม่ผ่านเครดิตบูโร		
	ตรวจสอบส่วนของ Confirm Document Complete ดังนี้		
	1.     ตรวจสอบหลังกด“บันทึกข้อมูลเอกสาร” จาก Menu ติดตามผล และ Menu กรอกใบสมัคร แล้ว จะต้องแสดง Popup : Have consent (Yes/No) และตรวจสอบเงื่อนไขของการกดปุ่ม ดังนี้		
	-       กรณีกดที่ปุ่ม Yes : ระบบจะแสดง Popup confirm case และระบบจะจัดเก็บข้อมูลการบันทึกผลการกดปุ่มไว้ให้ และรอดำเนินการ เพื่อรอส่งไปตรวจสอบ Credit Bureau 		
	-       กรณีกดที่ปุ่ม No : ระบบจะแสดง Popup confirm case และระบบจะจัดเก็บข้อมูลการบันทึกผลการกดปุ่มไว้ให้ และรอดำเนินการขั้นตอนถัดไป เพื่อรอ Allocate 		
			
	2.     ตรวจสอบหลังจากกดปุ่ม Popup Have consent (Yes/No) แล้วระบบจะแสดง Popup ยืนยัน Send case และตรวจสอบเงื่อนไขของการกดปุ่ม ดังนี้		
	1.     กรณีกดที่ปุ่ม Yes : ระบบส่งเคสไปตรวจสอบ Internal Criteria 		
	1.1.  หากผ่าน พนักงานเลือก Yes ในขั้นตอน “Have Consent Yes/No” ระบบจะทำการตรวจสอบผล DOPA ตามเคส ต่อไปนี้		
	-       ถ้าสถานะ DOPA “A” ระบบส่งเคสไปตรวจสอบ Credit Bureau		
	a.     กรณี Status “Pass, Not found, Cannot check” ระบบจะ Auto Allocate ไปยัง RL Screen ที่เมนู Recheck Key in Step1		
	b.     กรณี Status “IL3, BL3” ระบบจะ Auto Reject และส่ง SMS แจ้งลูกค้าหลังออกผล 30 นาที จากนั้นจะ Allocate case ไปยัง Change Customer Data System สำหรับ Key Address for reject letter. (IL3, BL3)		
	-       ถ้าสถานะ DOPA “B/C” ระบบจะ Auto Reject และส่ง SMS แจ้งลูกค้าหลังออกผล 30 นาที		
	-       ถ้าสถานะ DOPA “-/D/98/99” ระบบจะ Auto Allocate ไปยัง RL Screen ที่เมนู Recheck Key in Step1		
	1.2.  หากผ่าน พนักงานเลือก No ในขั้นตอน “Have Consent Yes/No” ระบบจะทำการตรวจสอบผล DOPA ตามเคส ต่อไปนี้		
	-       ถ้าสถานะ DOPA “-/A/D/98/99” ระบบจะ Auto Allocate ไปยัง RL Screen ที่เมนู Recheck Key in Step1		
	-       ถ้าสถานะ DOPA “B/C” ระบบจะ Auto Reject และส่ง SMS แจ้งลูกค้าหลังออกผล 30 นาที		
	1.3.  หากไม่ผ่าน ระบบจะ Auto Reject และส่ง SMS แจ้งลูกค้าหลังออกผล 30 นาที		
	2.     กรณีกดที่ปุ่ม No : ระบบจะ Redirect กลับไปที่หน้า Menu “ติดตามผล”		
	หมายเหตุ :		
	-       ระบบส่งเคสไปตรวจสอบ Internal Criteria หรือ Credit Bureau เมื่อเลือก Yes ที่ Pop up “Sent case to Boten Yes/No” เท่านั้น		
	-       ในกรณี Pending case ที่ลงผลโดย OC บน RL Screen เมื่อพนักงานทาการส่งเอกสารเพิ่มเติมผ่าน MB Staff ระบบยัง Allocate มาที่เมนูที่ทาการ Pending ไว้ โดยข้าม step pop up “Have Consent Yes/No” และการตรวจอบ Credit Bureau		
			
F-0004	-       ตรวจสอบส่วนของเมนู “Inquiry Reject by NCB for Send Reject Letter” ดังนี้		
	โดยตรวจสอบ Change Customer Data System ดังนี้		
	1.     ตรวจสอบ Inquiry Type “MB Staff” ว่าต้องสามารถใช้งานได้ และเมื่อพนักงานเลือก Type “MB Staff” แล้วกด “Find Data” ระบบมีการแสดงเคส IL3 และ BL3 ทั้งหมดที่ถูกส่งมาจาก MB Staff 		
	และตรวจสอบเงื่อนไขความสัมพันธ์ของ Type อื่น ที่ใช้งานบนระบบปัจจุบัน ดังนี้		
	-       Select Date : ทำการเลือก Result date จาก From date – To date (ย้อนหลังได้ไม่เกิน 90 วัน)		
	-       Business : แสดง Business RL และ IL เพื่อใช้ในการค้นหาข้อมูล		
	-       Type : สามารถเลือก By branch / Boten ได้		
	-       Branch : แสดง Branch ของ Business ที่เลือกเพื่อใช้ในการค้นหาข้อมูล		
	-       Ship to Address : เลือก Have address / Not Have address / ALL		
	o    Have address : แสดงรายการที่มีข้อมูลที่อยู่		
	o    Not Have address : แสดงรายการที่ไม่มีข้อมูลที่อยู่		
	o    ALL : แสดงรายการที่มีข้อมูล และไม่มีข้อมูลที่อยู่		
	-       กด “Find Data” ระบบจะแสดงข้อมูลดังเคสดังกล่าว		
	หมายเหตุ : เมื่อเลือก Type MB Staff และเงื่อนไขอื่น ๆ จะต้องแสดงผลเคสที่ถูกส่งจาก MB Staff ตามเงื่อนไขที่เลือกเพิ่มเติมนั้น ๆ		
	2.     ตรวจสอบ Link ข้อมูล Pop up “Key Ship to Address” บน Column “Ship to” เมื่อกด Link แล้ว ระบบจะแสดงหน้าต่าง Key address for reject letter และ Auto fill ข้อมูล รวมถึงแสดงเคสดังกล่าว โดยข้อมูลลูกค้าที่ Auto Fill ข้อมูล มีดังนี้		
	-       Application No (13 Digit ไม่มี Branch Code แสดงด้านหน้า)		
	-       ID No		
	-       Name – Surname		
	-       View Doc. (แสดงเอกสารลูกค้าทั้งหมดจนถึง Process การออกผล Reject)		
	รวมถึงแสดงผลตามเงื่อนไขของ Column “Ship to” แต่ละประเภท ดังนี้หรือไม่		
	-       “KEY” แสดงผลกรณี เคสดังกล่าวไม่ได้ Key Ship to 		
	-       “H” แสดงเมื่อ Key Address แล้ว เลือก Ship to Home 		
	-       “O” แสดงเมื่อ Key Address แล้ว เลือก Ship to Office		
	3.     ตรวจสอบการแสดงผล [Column: Desc]: ที่แสดงผลคำอธิบายของ Column Ship to โดยต้องแสดงผลให้สัมพันธ์กันดังนี้		
	-       “KEY” แสดงผลเป็น “KEY”		
	-       “H” แสดงผลเป็น “Home”		
	-       “O” แสดงผลเป็น “Office”		
	4.     ตรวจสอบการแสดงผล [Column: Reject by]: ที่แสดงผล USER ที่ทำเคส รายละเอียดดังนี้		
	-       กรณี Reject ที่ Step Key in แสดงผล USER ที่ Login RL Screen		
	-       กรณี Auto Reject ที่ Step Send case via MB Staff แสดงผล USER ที่ Log in MB Staff		
			
	5.     ตรวจสอบ Authorize OC (สำหรับส่วนที่เพิ่ม ตามบรรทัดที่มีการ Mark ตัวหนังสือสีน้ำเงิน) : ต้องสามารถเข้าใช้งานได้ทุกเมนูของระบบ Change Customer data System		
	 		
			
	6.     ตรวจสอบส่วนของ Key Address for Reject Letter ที่มีการเพิ่มเติมและปรับปรุง ดังนี้		
	1.     ตรวจสอบเมื่อกดที่ Link จากหน้า Inquiry Reject by NCB for Send Reject Letter แล้วระบบจะ Auto fill ข้อมูลของเคสดังกล่าวให้อัตโนมัติ โดยข้อมูลที่ Auto Fill มีดังนี้		
	-       Application No (13 Digit ไม่มี Branch แสดงด้านหน้า)		
	-       ID No		
	-       Name – Surname		
	-       View Doc. (แสดงเอกสารลูกค้าทั้งหมดจนถึง Process การออกผล Reject)		
	2.     ตรวจสอบเมื่อกดที่ปุ่ม Find Data จะแสดงรายละเอียด Auto Fill ของเคสนั้น ๆ ทั้งหมด		
			
F-0005	ตรวจสอบการพัฒนา RL Screen ดังนี้		
	-       ตรวจสอบที่เมนู “Recheck Key in Step1” โดยต้องแสดงผลการตรวจสอบ “Credit Bureau” 		
			
	และตรวจสอบการแสดงสถานะทั้งหมด ตามเงื่อนไขของสถานะ ดังนี้		
	-       ถ้าแสดง “Pass” กรณีผ่านเงื่อนไขเครดิตบูโร		
	-       ถ้าแสดง “Not found” กรณีตรวจสอบไม่พบเครดิต		
	-       ถ้าแสดง “Cannot check” กรณีไม่สามารถตรวจสอบเครดิตบูโรได้ *อาจจะเกิดจากความผิดพลาดของระบบ ต้องดาเนินการตรวจสอบอีกครั้ง		
	-       ถ้าแสดง “-” กรณี ยังไม่ได้ตรวจสอบเครดิตบูโร		
	ตรวจสอบกรณีแสดงสถานะ “–“ (ยังไม่ผ่านการตรวจสอบ Credit Bureau) เมื่อกดปุ่ม “Confirm” ระบบแสดง Pop up “Have Consent Yes/No”		
	-       หากเลือก Yes เอกสาร Consent สมบูรณ์ ระบบส่งข้อมูลตรวจสอบ Credit Bureau		
	-       หากเลือก No เอกสาร Consent ไม่สมบูรณ์ ระบบ Auto Pending PD11 “Incomplete Consent Letter”		
			
	ตรวจสอบกรณีแสดงสถานะ “Cannot check” เมื่อกดปุ่ม “Confirm” ระบบ Pop up “Confirm Resent Bureau”		
	-       หากเลือก Confirm ระบบส่งเคสตรวจสอบ Credit Bureau		
	-       หากเลือก Cancel ระบบปิด pop up และแสดงหน้าเดิม		
	ตรวจสอบกรณีแสดงสถานะ Pass หรือ Not found (ผ่านการตรวจสอบ Credit Bureau แล้ว) 		
	-       เมื่อกดปุ่ม “Confirm” ระบบแสดง Pop up “Send Document Complete Yes/No” ซึ่งระบบจะ Skip Process เมื่อเคสผ่านการตรวจสอบ Credit Bureau แล้ว		
F-0006	ตรวจสอบการพัฒนา CS Screen ในส่วนของ “BR Result Report” ดังนี้		
	-       ตรวจสอบการแสดงผลเคส Auto Reject case IL3,BL3 จากขั้นตอนการส่งเคสผ่าน MB Staff 		
			
	-       ตรวจสอบการแสดงผลของ [Column App no.]: โดยต้องแสดงผล Application no. ครบ 13 Digit และไม่มี Branch แสดงด้านหน้า		
	-       ตรวจสอบการแสดงผลของ [Column User]: โดยต้องแสดง USER ที่ทำเคส ตามรายละเอียดดังนี้		
	1.     กรณี Reject ที่ Step Key in แสดงผล USER ที่ Login RL Screen		
	2.     กรณี Auto Reject ที่ Step Send case via MB Staff แสดงผล USER ที่ Log in MB Staff		
F-0007	ตรวจสอบหน้า Report Reconcile ดังนี้		
	1.     ตรวจสอบว่ามีการแสดงผล [Column Status] สำหรับ Application Status (Auto Reject) 		
	2.     ตรวจสอบว่ามีการแสดงผล [Column Summary Data] สำหรับ Summary Data (Auto Reject … Case(S)) 		
			
F-0008	ตรวจสอบการแสดงผลของหน้าจอ เมนู “กรอกใบสมัคร” ส่วนของ Radio button จำนวนพนักงานที่ออก Activity ว่าแสดงผลตามเงื่อนไข ดังนี้		
	1.     กรณีเลือก 1 : ระบบ record “1” บน QV Report Field “MS20.No_of_Activity_Staff”.		
	2.     กรณีเลือก 2 : ระบบ record “2” บน QV Report Field “MS20.No_of_Activity_Staff”.		
			
	-       ตรวจสอบการเลือก Radio button ต้อง Required Field เท่านั้น โดยระบบจะ Default ค่าตั้งต้น เป็นตัวเลือกที่ 2 เสมอ		
F-0009	ตรวจสอบข้อมูลที่ Improve Report on QV ดังนี้		
	-       ตรวจสอบการเพิ่ม field “MS20.Number_of_Staff” บน QV Report (ถัง MS20)		
	-       ตรวจสอบเงื่อนไขการแสดงผล ว่าข้อมูลที่บันทึกไว้ใน Merge Card Process ผ่าน Mobile Staff เป็นไปตามเงื่อนไขที่กำหนดไว้ที่ ถัง MS20 		

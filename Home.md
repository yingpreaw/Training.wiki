🚩ITUAT-ASQL-01,ITUAT-ASQL-02
 ⛳️ ABRP
     👉ITUAT-ASQL-01 [10.177.230.21,1444]
 ⛳️ MSSQLSERVER	
     👉LIBTEST
     👉ITUAT-vSQL-01 [10.177.230.24,1433]
 ⛳️ MSSQL01	
     👉ยังไม่ได้ใช้	
     👉ITUAT-vSQL-05 [10.177.230.24,1455]
 ⛳️ MSSQL02	
     👉LIB09	
     👉ITUAT-vSQL-06 [10.177.230.24,1466]
 ⛳️ MSSQL03	
     👉LIB08	
     👉ITUAT-vSQL-07 [10.177.230.24,1477]
🚩ITUAT-HSQL-01,ITUAT-HSQL-02		
 ⛳️ HI-SUN
     👉LIB10	
     👉ITUAT-vSQL-02 [192.168.230.224,1433]
🚩F-0001 ตรวจสอบเมนู HOME
🚩F-0002	ตรวจสอบเมนู CLOSING CONTRACT
🚩F-0003	ตรวจสอบเมนู CHANGE DUE DATE
🚩F-0004	ตรวจสอบเมนู CAB RCL
🚩F-0005	ตรวจสอบเมนู REISSUE CARD
🚩F-0006	ตรวจสอบ TRANSACTION CHECKUP
🚩F-0007	ตรวจสอบระบบ AUTO PAY
🚩F-0008	ตรวจสอบระบบ CANCEL AUTO PAY
🚩F-0009	ตรวจสอบระบบ RESEND APPROVE CODE
🚩F-0010	ตรวจสอบระบบ REQUEST UPDATE SALARY
🚩F-0011	ตรวจสอบระบบ UPDATE SALARY (INTERVIEW)
🚩F-0012	ตรวจสอบระบบ CANCEL E-STATEMENT
🚩F-0013	ตรวจสอบระบบ RESEND SMS E-CONSENT
🚩F-0014	ตรวจสอบระบบ APPROVE CLOSING CONTRACT
🚩F-0015	ตรวจสอบระบบ APPROVE CHANGE DUE
🚩F-0016	ตรวจสอบระบบ APPROVE CAB RCL
🚩F-0017	ตรวจสอบระบบ APPROVE REISSUE CARD (FULL)
🚩F-0018	ตรวจสอบระบบ APPROVE REISSUE CARD (APPLY)
🚩F-0019	ตรวจสอบระบบ APPROVE TRANSACTION CHECKUP
🚩F-0020	ตรวจสอบระบบ APPROVE AUTO PAY
🚩F-0021	ตรวจสอบระบบ APPROVE CANCEL AUTO PAY
🚩F-0022	ตรวจสอบระบบ APPROVE UPDATE SALARY
🚩F-0023	ตรวจสอบระบบ APPROVE CANCEL E-STATEMENT
🚩F-0024	ตรวจสอบระบบ INQUIRY & REPORT
🚩F-0025	ตรวจสอบระบบ INQUIRY & REPORT E-CONSENT
🚩F-0026	ตรวจสอบระบบ MANAGE DOCUMENT (CL)
🚩F-0027	ตรวจสอบระบบ INQUIRY CHANGE CUSTOMER DATA
🚩F-0028	ตรวจสอบระบบ CHANGE ALLOCATE BRANCH
🚩F-0029	ตรวจสอบระบบ MANAGE TABLE CONTROL ALLOCATE
🚩F-0030	ตรวจสอบระบบ INQUIRY ALL
🚩F-0031	ตรวจสอบระบบ  INQUIRY NOTMATCH
🚩F-0032	ตรวจสอบระบบ REQ. ADD/EDIT BANK ACCOUNT
🚩F-0033	ตรวจสอบระบบ REQ. DELETE BANK ACCOUNT
🚩F-0034	ตรวจสอบระบบ APPROVE ADD/EDIT BANK ACCOUNT
🚩F-0035	ตรวจสอบระบบ APPROVE DELETE BANK ACCOUNT
🚩F-0036	ตรวจสอบระบบ REPORT ADD/EDIT/DELETE BANK ACCOUNT
🚩F-0037	ตรวจสอบระบบ MOBILE APP: CHANGE DUE
🚩F-0038	ตรวจสอบระบบ MOBILE APP: UPDATE SALARY
🚩F-0039	ตรวจสอบระบบ UMAY+: UPDATE SALARY
🚩F-0040	ตรวจสอบระบบ ECONSENT


[ImproveCustomerRequest_DataFlow.zip](https://github.com/yingpreaw/Training/files/14970977/ImproveCustomerRequest_DataFlow.zip)

คู่มือ สำหรับแก้ปัญหา RL Screen  กรณีขึ้น Error : Not Found Contract No. เป็น 0000-0000-0000-0000	
กรณีขึ้น Error : Not Found Contract No. เป็น 0000-0000-0000-0000	
ปัญหา เกิดจาก  มีการใช้งาน ID No.  เดียวกันที่หน้าจอ / ระบบอื่น ส่งผลให้ เมื่ออยู่ระหว่างกำลังออก contract ที่ระบบ RL ระบบจึงมีรายการ Transection Lock	
แนวทางแก้ไข การ End Job ที่ AS400 ที่ค้าง ทิ้ง แล้วทำการ ออก Contract ใหม่อีกครั้ง	
1	ทำการ Check Status Job ว่ามีการใช้งาน Log Transection Call Interface ที่ Table RLMS44
SELECT * FROM RLTEST.RLMS44 ORDER BY L4DATE  DESC	
2	ทำการ Work active Job ที่ AS400 ด้วย คำสั่ง WRKACTJOB
3	เคาะ ENTER
4	คลิก F7 เพื่อค้นหาด้วย Number ที่มีปัญหา
ช่อง String     ใส่เป็นเลข Number ที่มีปัญหา ที่ได้มากจาก RLMS$$	
ช่อง Colum    ใส่ *NUMBER	
5	ใส่ 4 เพื่อ End Job  เคาะ Enter
6	หลังจาก End Job เรียบร้อยแล้ว จะขึ้นข้อความแบบนี้ค่ะ

Gen Refinance [ Due 02/17/ 27 ]	
ได้ Case by Customer ใกล้เคียงกัน  โดยมีเงื่อนไขการ Gen ดังนี้
	- เป็นสัญญาที่มี OD Term 2-6 และมีอายุสัญญานับจาก 1st Due >= 18 เดือน
	- เป็นสัญญาที่มี Principle Balance >= 5*Instalment และมีการชำระเงินเข้ามาใน Port ที่แล้ว
	- ไม่เป็นสัญญาที่อยู่ในระบบ Legal / Fraud / C.A.L.
	- ไม่เป็นสัญญาที่มีสัญญาพ่วง HM / HP / สัญญาที่ยัง Un-sign / Vendor Buy Back
	- ไม่เป็นสัญญาที่มีสัญญาพ่วง RL เป็น due 17 / 27 ที่อยู่ใน Collection Port
	- ไม่เป็นลูกค้านิติบุคคล



67020185 : Revise Condition Reject Code SL42
ทำการขอขยาย UAT ถึงวันที่ 20/03/2024 เพื่อตรวจสอบให้ครบทุกเงื่อนไข เนื่องจาก ปริมาณกรณีที่เกี่ยวข้องในการทดสอบ ค่อนข้างหลายเคส และ การ Key ให้ตก Rank 1 ค่อนข้างยาก
ทาง IT นำเสนอ ใน fix Program เพื่อทดสอบ ==> ทางผู้ทดสอบยังไม่สะดวกใจให้ Fix Rank 1 ค่ะ
เงื่อนไขเดิม
- กรณีลูกค้าใหม่ตก Rank 1 และ Salary น้อยกว่า 10,000 Reject ด้วย Code SL42
New Customer Rank 1 and Salary < 10,000	Reject

เงื่อนไขใหม่
- กรณีลูกค้าใหม่ตก Rank 1 และ Salary น้อยกว่า 10,000 และ Business type เท่ากับ 04 
(Manufacturing) หรือ 05 (Merchant/Department Store) Reject ด้วย Code SL42

ดังนั้นจึงต้องทดสอบ กรณีดังต่อไปนี้
- กรณีการลำดับการเรียง Code Reject(Reject Code : IL10,SL19,SL42)
กรณีลูกค้า Rank1 and Salary 9,999 ได้ผล Result = SL42
กรณีลูกค้า Flag 3 Issuer Rank1 and Salary 9,999 ได้ผล Result = IL10
กรณีลูกค้า Flag 3 Issuer Rank0 and Salary 9,999 ได้ผล Result = IL10
กรณีลูกค้า Rank0 and Salary 9,999 ได้ผล Result = SL19
กรณีลูกค้า Rank0 and Salary 10,000 ได้ผล Result = SL19

- กรณีลูกค้าใหม่ตก Rank 1 และ Salary น้อยกว่า 10,000 
  และ Business type เท่ากับ 04 (Manufacturing) หรือ 05 (Merchant/Department Store) 
  จะได้ Reject ด้วย Code SL42

- กรณีลูกค้าใหม่ตก Rank 1 และ Salary น้อยกว่า 10,000 
  และ Business type ไม่เท่ากับ 04 (Manufacturing) หรือ 05 (Merchant/Department Store) 
  จะไม่ได้ Reject ด้วย Code SL42
[วิธีการ Export ข้อมูล BUSM BUSY.docx](https://github.com/yingpreaw/Training/files/14534479/Export.BUSM.BUSY.docx)


[Sample BUSM File.xls](https://github.com/yingpreaw/Training/files/14534480/Sample.BUSM.File.xls)

ทาง R2 ได้มีการ Deploy: ZFINR001: Trial Balance Report (BUSM, BUSY)ในส่วนของ Excel  ขึ้น Test System(UAT) ให้เรียบร้อยแล้วค่ะ
สามารถทดสอบ Export ข้อมูลได้จาก APP
 > Trial Balance - BUSM - Trial Balance report - BUSM

หมายเหตุ: ในส่วนของ BUSY หากปรับแก้ไขเรียบร้อยแล้ว จะแจ้งให้ทราบอีกครั้งค่ะ

หากมีข้อสอบถามเพิ่มเติม สามารถสอบถามข้อมูลได้ค่ะ

System Date : 18/01/2024
ตรวจสอบ Gen Port Process Due 17/01
ตรวจสอบ Layout + Raw File  Due 17 RL

- Schedule Type : Due
ทดสอบการโทร Raw File Enterprise

- RL Due 17/01  

ทดสอบการโทร Raw File AS400 

- RL Due 27/12
- RL/IL/PW/COLS Due 02/01

ตรวจสอบ Filter Outgouing  (CAL.1, CAL.2 ใช้ Filter Outgoing on AS400)
Prepare Case : แก้ไขเบอร์โทรใน 
ทั้งที่แบบ Change Tel และ Change Custimer Data
Check CallScreen 
    
- F3=Contract 
    
- F5=All Contract 
    
- F7=Add Note
    
- F10=Calculate
    
- F14=Change Tel.
    
- F15=Performance
Oper Dayend Biz  RL, IL, PW 18/01/2024 Open Date 19/01/2024 
Due 17 RL >> Gen Daily



ITUAT-APC-01	 : 	Call Screen , Autodial Process Center
ITUAT-APC-02	 : 	Call Screen , Autodial Process Center
ITUAT-AWAPI-02	 : 	UAT SPEED DESKTOP
ITUAT-AWAPI-03	 : 	Web Gateway (AS400),TransferRealTimeInterfaceAS400_API
ITUAT-BAPI-01	 : 	Contract API
ITUAT-BAPI-02	 : 	Contract API
ITUAT-CAPI-01	 : 	ChangeCust API
ITUAT-CAPI-02	 : 	ChangeCust API
ITUAT-CAPI-03	 : 	ChangeCust API
ITUAT-CAPI-04	 : 	ChangeCust API
ITUAT-CDBS-01	 : 	Database MSSQL
ITUAT-DBM-01	 : 	MySQL : Login Center
ITUAT-DBS-01	 : 	SQL DB : Mobile Customer 
ITUAT-GAPI-01	 : 	General API
ITUAT-GAPI-02	 : 	General API
ITUAT-GAPI-03	 : 	General API
ITUAT-GAPI-04	 : 	General API
ITUAT-INET-10	 : 	Web Application : Portal Login, Login Center
ITUAT-INET-23	 : 	Web Application : SSA (Restful API (VIP)), ITaaS
ITUAT-INET-25	 : 	Web Application : ITaaS
ITUAT-INTRA-18	 : 	Web Application : Flag fullfill
ITUAT-INTRA-30	 : 	Web Application : Self Service
ITUAT-SSO-01	 : 	Single sign-on
ITUAT-SSO-02	 : 	Single sign-on
UAT-DC-02	 : 	DC
UAT-DC-03	 : 	DC



https://online.visual-paradigm.com/w/txmhbsyw/diagrams/#diagram:workspace=txmhbsyw&proj=0&id=4&type=Flowchart%2FSwimlaneDiagram


![cloud-server-png-25488](https://github.com/yingpreaw/Training/assets/117055745/d95a0bb4-6fdf-4cf4-a1c9-299002217b8d)





[Filling Order.vpd.pdf](https://github.com/yingpreaw/Training/files/14422224/Filling.Order.vpd.pdf)






![m2i8d3K9N4b1G6G6](https://github.com/yingpreaw/Training/assets/117055745/82966a86-7781-4347-9f1a-ba15743607d8)




![image](https://github.com/yingpreaw/Training/assets/117055745/ccba2e08-8dab-4752-89b2-b2ac48d6b750)





![visual-studio-icon-png-4](https://github.com/yingpreaw/Training/assets/117055745/edfaa5d7-ed98-4bed-9eb1-9df40780fedf)




![developer](https://github.com/yingpreaw/Training/assets/117055745/634def35-9b7f-4e7d-af3c-7bdbfb0edfdc)


[Check List Link WRICEF.xlsx](https://github.com/yingpreaw/Training/files/14371572/Check.List.Link.WRICEF.xlsx)

[[Sci_Gantt].pptx](https://github.com/yingpreaw/Training/files/14374437/Sci_Gantt.pptx)

[Sun31012024.zip](https://github.com/yingpreaw/Training/files/14236500/Sun31012024.zip)

[Filling Order.vpd.pdf](https://github.com/yingpreaw/Training/files/14335252/Filling.Order.vpd.pdf)
![messageImage_1708423088893](https://github.com/yingpreaw/Training/assets/117055745/d639815a-297e-4353-ab4f-c8e86306f27a)


[Easy Buy_UAT Deliverable Phase 3.pdf](https://github.com/yingpreaw/Training/files/14342923/Easy.Buy_UAT.Deliverable.Phase.3.pdf)

[Easy Buy_Cut_over_Deliverable Phase 4.pdf](https://github.com/yingpreaw/Training/files/14342925/Easy.Buy_Cut_over_Deliverable.Phase.4.pdf)

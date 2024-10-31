
[สเปรดชีตไม่มีชื่อ (1).xlsx](https://github.com/user-attachments/files/17266957/1.xlsx)


![333344](https://github.com/user-attachments/assets/c6171815-8729-4a89-b653-7de00dd1b095)


![554498](https://github.com/user-attachments/assets/c9bedee3-2504-462a-b19e-611cd0bed352)

[สเปรดชีตไม่มีชื่อ.xlsx](https://github.com/user-attachments/files/16923037/default.xlsx)

![Capture](https://github.com/user-attachments/assets/c4774548-b630-4207-b024-a6f03e90c676)

..
[Untitled spreadsheet (2).xlsx](https://github.com/user-attachments/files/16106445/Untitled.spreadsheet.2.xlsx)

[Untitled spreadsheet (1).xlsx](https://github.com/user-attachments/files/16106300/Untitled.spreadsheet.1.xlsx)

5196824f0df1034330312fa95fb47b1c1355d1f27e0cd3400eeaa4b0a2ee663a
https://uat-grader.ndid.co.th:19443/grader/web/member/dashboard

เรียน ทุกท่าน 

            แจ้งงดใช้งาน D104KPLM (LIB10) and ITUAT-HSQL-01,02 
            ในวันที่ 21/06/2024 – 28/06/2024 รายละเอียดตามด้านล่าง
            เพื่อทำการ Prepare data สำหรับ UAT Migrate AS400 HISUN 
                
                ** ฝากแจ้ง น้องๆในทีมด้วยนะคะ **


F-0001 แก้ไขรายการบางส่วนใน BRD_CampaignDB-GenData_Phase2.1 0%	
F-0002 หน้าจอ CS Screen – [F1] All Message	32% DF - Gen Target
F-0003 หน้าจอ Telesales : Allocate Port(Campaign) 0% DF - Gen Target	
F-0004 หน้าจอ Telesales : Allocate Port Inquiry 0% DF - Gen Target	
F-0005 หน้าจอ Telesales : Campaign	0% DF - Gen Target		
F-0006 หน้าจอ Customer List เมนู Telesales Campaign (CL) 	0% DF - Gen Target
F-0007 Transfer Telesales 0%	DF - Gen Target	
F-0008 Day End: Telesales Delete Expire Allocate	44%	
F-0009 หน้าจอ Manage Umay+ Web (SMS on Web) : Gen Target/Gen SMS (Day End) 27% DEFECTS
F-0010 Day End: Check Campaign Action 0%	
F-0012 Dashboard 28% Defects
F-0013 Day End: Calculate Special MGM GV	0%	


http://172.26.230.73/MngUserAS400/MngAS400User.aspx
⛳️ Timeline  66100147 CampaignDB > GenData Phase 2.1
F-0011 CS Screen :: [F13] Report Control Stock GV
   👉 19/6/2024 - 21/6/2024
F-0012 CS Screen :: [F13] Report Monitor Introducer and GV Redeem
   👉 19/6/2024 - 21/6/2024
F-0009 CS Screen :: [F13] Receive Gift Voucher
Key case , approve , AUTO SMS
   👉 24/6/2024 - 2/7/2024
F-0010 CS Screen :: [F12] View and Receive Gift Voucher 
Receive GV ,  Report
   👉 24/6/2024 - 2/7/2024
F-0013 Day End : Auto SMS MGM
   👉 24/6/2024 - 2/7/2024
F-0005 CS Screen :: [F13] Set Up GV Value & Cost per item 
Recheck ทั้งหมดหลังการ Receive GV
   👉 1/7/2024 - 2/7/2024
F-0006 CS Screen :: [F13] Control Stock by Branch
   👉 1/7/2024 - 2/7/2024
F-0007 CS Screen :: [F13] Inquiry Stock GV by Branch
   👉 1/7/2024	2/7/2024
F-0023 ตรวจสอบ Transfer Telesales
   👉 1/7/2024 - 2/7/2024
F-0024 ตรวจสอบ Day End :: Check Campaign Action
   👉 1/7/2024 - 2/7/2024
F-0020 Qlikview
   👉 3/7/2024 - 4/7/2024



Update Progress 66100147 CampaignDB > GenData Phase2
👉 UAT ผ่านแล้ว 100% [3/24]
🚩F-0003 Reason Code for Payment Card 
🚩F-0004 Set Up GV Code & Description 
🚩F-0015 หน้าจอ Manage Umay+ Web (SMS on Web) : Inquiry SMS/Target 

👉 รอทดสอบครบ flow อีกครั้ง [3/24]
🚩F-0005 Set Up GV Value & Cost per item	96% 
🚩F-0006 Control Stock by Branch	91% 
🚩F-0007 Inquiry Stock GV by Branch	75% 


👉  มี Defect [4/24]
🚩F-0002 JD Authorize Menu 14%
🚩F-0011 Report Control Stock GV 0%
🚩F-0012 Report Monitor Introducer and GV Redeem 0%
🚩F-0016 หน้าจอ Manage Umay+ Web (SMS on Web) : Confirm SMS(Verify & Confirm) (Day End) 85%

👉 ยังไม่ได้ส่งเข้า UAT [11/24]
🚩F-0009 Receive Gift Voucher
🚩F-0010 [F12] View and Receive Gift Voucher (AS400 RLIGV01)
🚩F-0013 Day End : Auto SMS MGM :: Gen Target MGM Auto SMS Day End
🚩F-0017 Telesales : Allocate Port(Campaign)
🚩F-0018 Telesales : Campaign ใน Campaign DB
🚩F-0019 Day End :: Telesales Delete Expire Allocate
🚩F-0020 Qlikview
🚩F-0021 F1] All Message
🚩F-0022 Telesales Campaign (CL)
🚩F-0023 Transfer Telesales
🚩F-0024 Day End :: Check Campaign Action

👉 ยกเลิก UAT [3/24]
🚩F-0001	Migrate Data AS400 to Enterprise DB
เฉพาะ Campaign ใน Phase 2.1 (Campaign Type = ‘MGM’ และ Benefit = ‘GV)"	0%	
	F-0001: ยกเลิกการ Migrate Data จาก AS400 table CSDB00 ไป Enterprise DB table CustomerCampaign [67040318]
🚩F-0008	Approve Benefit: GV on RL Screen :: Save Introducer and Calucate GV Amount	0%	
	ยกเลิก function F-0008: Approve Benefit: GV on RL Screen :: Save Introducer and Calculate GV Amount [67040318]
🚩F-0014	หน้าจอ Manage Umay+ Web (SMS on Web) : Gen Target/Gen SMS (Day End) 	70%	
	F-0014: ยกเลิก ในส่วนของข้อ 2) Request Gen Target Campaign & Send SMS (Day End) และ Request Send SMS (Day End) [67040318]



🚩F-0001  โปรแกรม EXE  เพื่อออกแบบรายงานให้กับ ธปท จำนวน 2 รายงาน
          - รายงานข้อมูลสัญญาของสินเชื่อส่วนบุคคลรายสัญญา (PLC)
          - รายงานข้อมูลยอดคงค้างของสินเชื่อส่วนบุคคลรายสัญญา (PLO)

🚩F-0002  แบบรายงานข้อมูลสัญญาของสินเชื่อส่วนบุคคลรายสัญญา 	
เงื่อนไขการ ออก Report ในแต่ละ Element
          1. รหัสสถาบัน
          2. งวดข้อมูล
          3. รหัสของผู้กู้
          4. ประเภทรหัสของผู้กู้
          5. ชื่อผู้กู้
          6. วันเกิดของผู้กู้
          7. ภาวะการทำงาน มีเงื่อนไขในการจับข้อมูลดังนี้
          8.อาชีพของผู้กู้
          9. อาชีพของผู้กู้กรณีอื่นๆ
          10. ประเภทธุรกิจของกิจการที่ผู้กู้ทำงาน
          11. การพิจารณารายได้รวมของผู้บริโภค / การพิจารณาวงเงินสินเชื่อ
          12. รายได้
          13. เลขที่สัญญา
          14. วันที่เริ่มสัญญา
          15. วันที่สิ้นสุดสัญญา
          16. ประเภทสินเชื่อ
          17. วัตถุประสงค์การกู้
          18. วงเงินสินเชื่อ
          19. อัตราดอกเบี้ย เบี้ยปรับ ค่าปรับ ค่าบริการ ค่าธรรมเนียมใด ๆ
          20. หลักประกัน
          21. ประเภทรถ
          22. มูลค่ารถ
          23. ประเภทสินเชื่อภายใต้การกำกับ
          24. สินเชื่อดิจิทัล
						
🚩F-0003  โปรแกรมการ Generate Report	ให้ Auto Generate	Report 		
          - Report BOT : จะ Generate ทุกวันที่ 1 ของเดือน
          - Report PLC , PLO : จะ Generate ทุกวันที่ 2 ของเดือน

🚩F-0004	Loan For Personal Consumption (LPC). เพื่อนำส่ง BOT ในปี 2021 
          - ลูกค้าที่เปิดสัญญาใหม่ (RL/IL) ในช่วงเดือนที่ออกรายงาน จะต้องแสดงข้อมูลในรายงาน
          - ลูกค้าที่เปิดสัญญาใหม่ (RL/IL) ตั้งแต่ปี 2021  มีการ เพิ่ม/ลด TCL ในช่วงเดือนที่ออกรายงาน จะต้องแสดงข้อมูลในรายงาน
          - ต้องไม่ออกเลขที่สัญญาซ้ำ


[Untitled spreadsheet.xlsx](https://github.com/user-attachments/files/15777262/Untitled.spreadsheet.xlsx)
[Untitled spreadsheet.xlsx](https://github.com/user-attachments/files/15777262/Untitled.spreadsheet.xlsx)

🚩 Update ผู้ถือครองล่าสุด as of 24 May 2024
1.พี่องุ่น👉 บัตรคล้องคอ:P2512018 ⛳️ บัตรเข้าตึก: ESB 1237
2.ปุ๋ย👉 บัตรคล้องคอ:P3511020 ⛳️ บัตรเข้าตึก: ESB 1238
3.เปรี้ยว👉 บัตรคล้องคอ:P4103005 ⛳️ บัตรเข้าตึก: ESB 1239
4.เตริ๊ด👉 บัตรคล้องคอ:P4111010 ⛳️ บัตรเข้าตึก: ESB 0445
5.กิจ👉 บัตรคล้องคอ:008 ⛳️ บัตรเข้าตึก: ESB 1240
6. บัต👉 บัตรคล้องคอ:014 ⛳️ บัตรเข้าตึก: ESB 1241
7. เจ👉 บัตรคล้องคอ:092 ⛳️ บัตรเข้าตึก: ESB 1244
8. นัท👉 บัตรคล้องคอ:039 ⛳️ บัตรเข้าตึก: ESB 1246
9.ใบปอ👉 บัตรคล้องคอ:015⛳️ บัตรเข้าตึก: ESB 1250
10.จุ้ย👉 บัตรคล้องคอ:093⛳️ บัตรเข้าตึก: ESB 1249
11.มิ้ง👉 บัตรคล้องคอ:025⛳️ บัตรเข้าตึก: ESB 1242
12.เมย์👉 บัตรคล้องคอ:091⛳️ บัตรเข้าตึก: ESB 1245
13.แอม👉 บัตรคล้องคอ:098⛳️ บัตรเข้าตึก: ESB 0274
14.โหน่ง👉 บัตรคล้องคอ:080⛳️ บัตรเข้าตึก: ESB 0328
15.มิ้งค์👉 บัตรคล้องคอ:076⛳️ บัตรเข้าตึก: ESB 0840
16.กอล์ฟ👉 บัตรคล้องคอ:100⛳️ บัตรเข้าตึก: ESB 0240
17.เอิร์ธ👉 บัตรคล้องคอ:086⛳️ บัตรเข้าตึก: ESB 0876
18.น้ำตาล👉 บัตรคล้องคอ:106⛳️ บัตรเข้าตึก: ESB 0485
19.อัยย์น่า👉 บัตรคล้องคอ:109⛳️ บัตรเข้าตึก: ESB 0717
20.แก๊ป👉 บัตรคล้องคอ:110⛳️ บัตรเข้าตึก: ESB 0827
21.เก๋👉 บัตรคล้องคอ:121⛳️ บัตรเข้าตึก: ESB 0850
22.เอ๊ะ👉 บัตรคล้องคอ:122⛳️ บัตรเข้าตึก: ESB 0872
23.ฝน👉 บัตรคล้องคอ:022⛳️ บัตรเข้าตึก: ESB 0273
24.บิ๊กเอ็ม👉 บัตรคล้องคอ:127⛳️ บัตรเข้าตึก: ESB 0273
25.อาย👉 บัตรคล้องคอ:123⛳️ บัตรเข้าตึก: ESB 0148
26.แนน👉 บัตรคล้องคอ:125⛳️ บัตรเข้าตึก: ESB 0163
26.กวาง👉 บัตรคล้องคอ:139⛳️ บัตรเข้าตึก: ESB 0198
27.เรียว👉 บัตรคล้องคอ:107⛳️ บัตรเข้าตึก: ESB 0411
28.แพรว👉 บัตรคล้องคอ:150⛳️ บัตรเข้าตึก: ESB 0856
29.เกตุ👉 บัตรคล้องคอ:126⛳️ บัตรเข้าตึก: ESB 0860
30.เซฟ👉 บัตรคล้องคอ:124⛳️ บัตรเข้าตึก: ESB 0865
31.นิน👉 บัตรคล้องคอ:123⛳️ บัตรเข้าตึก: ESB 0163
32.บอส👉 บัตรคล้องคอ:094⛳️ บัตรเข้าตึก: ESB 1248
33.มัช👉 บัตรคล้องคอ:074⛳️ บัตรเข้าตึก: ESB 1243
34.มด👉 บัตรคล้องคอ:041⛳️ บัตรเข้าตึก: ESB 1247




![1715917413695](https://github.com/yingpreaw/Training/assets/117055745/1b49f403-121e-4d9b-9475-9d510fd610b5)
![1715917402386](https://github.com/yingpreaw/Training/assets/117055745/3b2f51f8-f611-4d3c-b5d7-c63f1c6d3d32)

🚩Update Progress | Hi-Sun Cust Req
⛳️Function ที่ส่ง SIT แล้ว ทั้งหมด  [5/40]
F-0002👉 เมนู : Closing Contract	67%
F-0004👉 เมนู : CAB RCL	73%
F-0007👉 เมนู : Auto Pay	76%
F-0020👉 เมนู : Approve Auto Pay	36%
F-0021👉 เมนู : Approve Cancel Auto Pay
⛳️Function ที่ยังไม่ได้ส่ง SIT [35/40]
F-0001👉 เมนู Main menu: HOME
F-0003👉 เมนู : Change Due Date
F-0005👉 เมนู : Reissue Card
F-0006👉 เมนู : Transaction Checkup
F-0008👉 เมนู : Cancel Auto Pay
F-0009👉 เมนู : Resend Approve Code
F-0010👉 เมนู : Request Update Salary
F-0011👉 เมนู : Update Salary (Interview)
F-0012👉 เมนู : CANCEL E-STATEMENT
F-0013👉 เมนู : Resend SMS E-Consent
F-0014👉 เมนู : Approve Closing Contract
F-0015👉 เมนู : Approve Change Due
F-0016👉 เมนู : Approve CAB RCL
F-0017👉 เมนู : Approve Reissue Card (FULL)
F-0018👉 เมนู : Approve Reissue Card (APPLY)
F-0019👉 เมนู : Approve Transaction Checkup
F-0022👉 เมนู : Approve Update Salary
F-0023👉 เมนู : APPROVE CANCEL E-STATEMENT
F-0024👉 เมนู : Inquiry & Report
F-0025👉 เมนู : Inquiry & Report E-consent
F-0026👉 เมนู : MANAGE DOCUMENT (CL)
F-0027👉 เมนู : INQUIRY CHANGE CUSTOMER DATA
F-0028👉 เมนู : CHANGE ALLOCATE BRANCH
F-0029👉 เมนู : MANAGE TABLE CONTROL ALLOCATE
F-0030👉 เมนู : INQUIRY ALL
F-0031👉 เมนู : INQUIRY NOTMATCH
F-0032👉 เมนู : Req. Add/Edit Bank Account
F-0033👉 เมนู : Req. Delete Bank Account
F-0034👉 เมนู : Approve Add/Edit Bank Account
F-0035👉 เมนู : Approve Delete Bank Account
F-0036👉 เมนู : Report Add/Edit/Delete Bank Account
F-0037👉 เมนู : Mobile App: Change due
F-0038👉 เมนู : Mobile App: Update salary
F-0039👉 เมนู : Umay+: Update salary
F-0040👉 เมนู : Econsent



F-0001	[Auto_Allocate]_ทดสอบ_WalkIn_KeyInStep1_UmayCard	1
F-0001	[Auto_Allocate]_ทดสอบ_WalkIn_KeyInStep1_VirualCard	4

F-0002	[Auto_Allocate]_ทดสอบ_MobileStaff_ReCheckKeyInStep1	32



F-0001	New case				16
F-0007	New case				14
F-0021	New case				16
F-0026	New case				8
F-0037	New case				3


[Phantom PowerPoint Template Dark.pptx](https://github.com/yingpreaw/Training/files/15143033/Phantom.PowerPoint.Template.Dark.pptx)
[Phantom PowerPoint Template Light.pptx](https://github.com/yingpreaw/Training/files/15143034/Phantom.PowerPoint.Template.Light.pptx)





![—Pngtree—business office icon pattern decorative_14135513](https://github.com/yingpreaw/Training/assets/117055745/bfb1ff45-9ac5-4d04-a575-f82306b47545)


[alestra-powerpoint.zip](https://github.com/yingpreaw/Training/files/15052723/alestra-powerpoint.zip)
[DA-(01).pptx](https://github.com/yingpreaw/Training/files/15052726/DA-.01.pptx)
[DA-(02)--Dark.pptx](https://github.com/yingpreaw/Training/files/15052727/DA-.02.--Dark.pptx)
[DA-(02)--Light.pptx](https://github.com/yingpreaw/Training/files/15052728/DA-.02.--Light.pptx)
[DA-(03)--Dark.pptx](https://github.com/yingpreaw/Training/files/15052730/DA-.03.--Dark.pptx)
[DA-(03)--Light.pptx](https://github.com/yingpreaw/Training/files/15052732/DA-.03.--Light.pptx)
[DA-(04)--Dark.pptx](https://github.com/yingpreaw/Training/files/15052733/DA-.04.--Dark.pptx)
[DA-(04)--Light.pptx](https://github.com/yingpreaw/Training/files/15052734/DA-.04.--Light.pptx)
[DA-(05)--Dark.pptx](https://github.com/yingpreaw/Training/files/15052735/DA-.05.--Dark.pptx)
[DA-(05)--Light.pptx](https://github.com/yingpreaw/Training/files/15052736/DA-.05.--Light.pptx)
[DA-(06)--Dark.pptx](https://github.com/yingpreaw/Training/files/15052737/DA-.06.--Dark.pptx)
[DA-(06)--Light.pptx](https://github.com/yingpreaw/Training/files/15052738/DA-.06.--Light.pptx)
[DA-(07)--Dark.pptx](https://github.com/yingpreaw/Training/files/15052739/DA-.07.--Dark.pptx)
[DA-(07)--Light.pptx](https://github.com/yingpreaw/Training/files/15052740/DA-.07.--Light.pptx)
[DA-(08)--Dark.pptx](https://github.com/yingpreaw/Training/files/15052741/DA-.08.--Dark.pptx)
[DA-(08)--Light.pptx](https://github.com/yingpreaw/Training/files/15052742/DA-.08.--Light.pptx)
[DA-(09).pptx](https://github.com/yingpreaw/Training/files/15052743/DA-.09.pptx)
[DA-(10).pptx](https://github.com/yingpreaw/Training/files/15052744/DA-.10.pptx)


[Quattro PowerPoint Template Dark.pptx](https://github.com/yingpreaw/Training/files/15052746/Quattro.PowerPoint.Template.Dark.pptx)
[Quattro PowerPoint Template Light.pptx](https://github.com/yingpreaw/Training/files/15052747/Quattro.PowerPoint.Template.Light.pptx)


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





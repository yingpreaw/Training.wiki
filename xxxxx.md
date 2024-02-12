เรียน ท่านที่เกี่ยวข้องค่ะ


          เนื่องจากตอนนี้ทาง IT มีการ migrate data as400 ทำให้ Job ที่เกี่ยวข้องกับ data Base as400 ไม่สามารถทำการ UAT ได้ในขนาดนี้ ถ้าระบบใช้งานได้ จะดำเนินการแจ้งให้ทำการ UAT อีกครั้งค่ะ 



S:\SAP Accounting System\Procurement	Ex.Filename	D:\Procurement
21		

S:\SAP Accounting System\Accounting	Ex.Filename	D:\Accounting

วันที่ ⏰️12.022024 🔥เริ่มตั้งแต่ 12.00 น. เป็นต้นไป  จะมี UAT  ในส่วนของ Change Control
👉การ Set up Folder ที่ Siam-file-02 ที่ใช้ในการวางไฟล์ ที่ต้องการให้น้อง BOT หยิบไป Run
👉หลักการทำงาน ของการ Auto การหยิบไฟล์ หลังจากที่ User วางไฟล์ที่ Siam-file-02 แล้ว

🚩Concept ในการทำงาน
1. Path ที่ Oper ใช้ในการวางไฟล์ S:\SAP Accounting System\Accounting
2. หลังจากวางไฟล์ที่เกี่ยวกับ As400 ทุก Business ไปวางที่ Server Robot 👉01_ManageWorkflows\01_Input
    ⭐ตัวอย่าง ชื่อไฟล์ ✅Data_Workflow_Template

วันที่ ⏰️12.022024 🔥เริ่มตั้งแต่ 12.00 น. เป็นต้นไป  จะมี UAT  ในส่วนของ Oper
👉การ Set up Folder ที่ Siam-file-02 ที่ใช้ในการวางไฟล์ ที่ต้องการให้น้อง BOT หยิบไป Run
👉หลักการทำงาน ของการ Auto การหยิบไฟล์ หลังจากที่ User วางไฟล์ที่ Siam-file-02 แล้ว

🚩Concept ในการทำงาน
1. Path ที่ Oper ใช้ในการวางไฟล์ S:\SAP Accounting System\Accounting
2. หลังจากวางไฟล์ที่เกี่ยวกับ As400 ทุก Business ไปวางที่ Server Robot 👉02_AS400\01_Input
    ⭐ตัวอย่าง ชื่อไฟล์	
    ✅SUNRL999
    ✅SUNIL999
    ✅SUNPW999
    ✅SUNHM999
    ✅SUNPL999
    ✅SUNPM999
    ✅SUNPH999
3. หลังจากวางไฟล์ที่เกี่ยวกับ Financial ไปวางที่ Server Robot 👉03_Financial\01_Input
    ⭐ตัวอย่าง ชื่อไฟล์ ✅SUNLN999	
4. หลังจากวางไฟล์ที่เกี่ยวกับ Data Monthly  ไปวางที่ Server Robot 👉02_AS400\01_Input
    ⭐ตัวอย่าง ชื่อไฟล์	
    ✅GLJR02_0266	02_AS400\01_Input
    ✅GNG002_0266_NORMAL	02_AS400\01_Input
    ✅GNG002_0266_REVERSE	02_AS400\01_Input


3. หลังจากวางไฟล์ที่เกี่ยวกับ Expense ขาเบิก จะ Move file ไปวางที่ Server Robot 👉01_Expense\02_ClearPayment\01_Input
    ⭐ตัวอย่าง ชื่อไฟล์ ✅ES Clear Cash Advance 01022024	
4. หลังจากวางไฟล์ที่เกี่ยวกับ Expense ขาเบิก จะ Move file ไปวางที่ Server Robot 👉04_Payroll\01_Input
    ⭐ตัวอย่าง ชื่อไฟล์ ✅Perm Accounting (October) 24112023	
5. หลังจากวางไฟล์ที่เกี่ยวกับ Expense ขาเบิก จะ Move file ไปวางที่ Server Robot 👉04_Payroll\01_Input
    ⭐ตัวอย่าง ชื่อไฟล์ ✅Temp Accounting (October) 24112023
6. หลังจากวางไฟล์ที่เกี่ยวกับ Expense ขาเบิก จะ Move file ไปวางที่ Server Robot 👉04_Payroll\02_WorkingFiles
    ⭐ตัวอย่าง ชื่อไฟล์ ✅Payroll_WorkingFile_Perm Accounting (October) 24112023	
7. หลังจากวางไฟล์ที่เกี่ยวกับ GL Permanent / GL Temporary / Cost Center จะ Move file ไปวางที่ Server Robot 👉Config\04_Payroll
    ⭐ตัวอย่าง ชื่อไฟล์ ✅01_Mapping_Salary	
8. หลังจากวางไฟล์ที่เกี่ยวกับ รายการที่ต้องการทำ Upload AP จะ Move file ไปวางที่ Server Robot 👉05_UploadAP\01_Input
    ⭐ตัวอย่าง ชื่อไฟล์ ✅XXXXXXXX_Supplier Invoice Chq. Due 1 Jan 2024 AP	
9. หลังจากวางไฟล์ที่เกี่ยวกับ รายการที่ต้องการทำ Mass Asset Transfer จะ Move file ไปวางที่ Server Robot 👉06_MassAsset\01_Input
    ⭐ตัวอย่าง ชื่อไฟล์ ✅MassAssetTransfer 01052024	
10. หลังจากวางไฟล์ที่เกี่ยวกับ รายการที่ต้องการทำ Mass Print Voucher จะ Move file ไปวางที่ Server Robot 👉07_MassPrint\01_Input
    ⭐ตัวอย่าง ชื่อไฟล์ ✅PXXXXXXX_MassPrintVoucher 01052024	
11. หลังจากวางไฟล์ที่เกี่ยวกับ COA / House Bank / Assignment จะ Move file ไปวางที่ Server Robot  👉Master
    ⭐ตัวอย่าง ชื่อไฟล์ ✅02_ESB_Mapping	
12. หลังจากวางไฟล์ที่เกี่ยวกับ วันหยุด จะ Move file ไปวางที่ Server Robot 👉Master
    ⭐ตัวอย่าง ชื่อไฟล์ ✅03_Holiday	
13. หลังจากวางไฟล์ที่เกี่ยวกับ Master Emil จะ Move file ไปวางที่ Server Robot 👉Master
    ⭐ตัวอย่าง ชื่อไฟล์ ✅04_Master_Email	




 👉Retrieve Master Bank Account
 👉ZFINI007 (RPA) : Interface Expense(ขาเบิก)
 👉ZFINI007 (RPA) : Interface Expense(ขาเคลียร์)
 👉ZFINI002 (RPA) : Interface AS400
 👉ZFIN003 (RPA) : Interface Financial
 👉ZFINI007 (RPA) : Interface Payroll
 👉ZFINI008 (RPA) : Mass Asset Transfer
 👉ZFINF003 (RPA) : Mass Voucher Print Form
 👉ZFINF001 (RPA) : Upload AP Invoice
 👉ZMMC002 (RPA) : Import Purchase Workflow
[ESB_AfterGolive Report_day_6_20240208.pptx](https://github.com/yingpreaw/Training/files/14220379/ESB_AfterGolive.Report_day_6_20240208.pptx)


kittikhunngamwong@gmail.com
srianan.kamonchanok@gmail.com 
saranya.chinsor@gmail.com 

Mr. Ratchanon Jumpa	sharamakab@gmail.com
Miss. Saranya Chinsorranunt	saranya.chinsor@gmail.com
Miss Kamonchanok Srianan	srianan.kamonchanok@gmail.com
Mr. Panuwat Rujirawanich	
Mr. Kittikhun Ngamwong	kittikhunngamwong@gmail.com
<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/p4103005/AppData/Local/Temp/1/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/p4103005/AppData/Local/Temp/1/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Tahoma, sans-serif;
	mso-font-charset:222;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl66
	{font-size:9.0pt;
	font-family:Leelawadee, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#D9E1F2;
	mso-pattern:#D9E1F2 none;}
.xl67
	{color:white;
	font-weight:700;
	font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#4472C4;
	mso-pattern:#4472C4 none;
	white-space:normal;}
.xl68
	{font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#D9E1F2;
	mso-pattern:#D9E1F2 none;}
.xl69
	{font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;}
.xl70
	{font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;}
.xl71
	{font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#D9E1F2;
	mso-pattern:#D9E1F2 none;}
.xl72
	{font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;}
.xl73
	{font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#D9E1F2;
	mso-pattern:#D9E1F2 none;}
.xl74
	{font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;}
.xl75
	{color:white;
	font-weight:700;
	font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#4472C4;
	mso-pattern:#4472C4 none;
	white-space:normal;}
.xl76
	{font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid #8EA9DB;
	border-left:.5pt solid windowtext;
	background:#D9E1F2;
	mso-pattern:#D9E1F2 none;}
.xl77
	{font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid #8EA9DB;
	border-left:.5pt solid windowtext;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


User   Name | email
-- | --
Mr. Ratchanon   Jumpa | sharamakab@gmail.com
Miss. Saranya   Chinsorranunt | saranya.chinsor@gmail.com
Miss   Kamonchanok Srianan | srianan.kamonchanok@gmail.com
Mr. Panuwat   Rujirawanich |  
Mr. Kittikhun Ngamwong | kittikhunngamwong@gmail.com



</body>

</html>



[automate roadmap2024.pptx](https://github.com/yingpreaw/Training/files/14157857/automate.roadmap2024.pptx)

![1698374676507](https://github.com/yingpreaw/Training/assets/117055745/8963eaa0-b38e-4c29-922b-574a6e629d0a)


[ที่เก็บถาวร.zip](https://github.com/yingpreaw/Training/files/12785367/default.zip)
[(Outline) Data Driven in Action for Champions.docx](https://github.com/yingpreaw/Training/files/12785370/Outline.Data.Driven.in.Action.for.Champions.docx)
[Course Outline - Test-Driven Development with Java and Spring Boot.docx](https://github.com/yingpreaw/Training/files/12785371/Course.Outline.-.Test-Driven.Development.with.Java.and.Spring.Boot.docx)
[textFilter.textFilter25A4896A83E0487089E2B90C9AE57C8A.2.2.8.0.pbix.zip](https://github.com/yingpreaw/Training/files/12827737/textFilter.textFilter25A4896A83E0487089E2B90C9AE57C8A.2.2.8.0.pbix.zip)

1.	System landscape SAP
2.	Connectivity 
3.	Application Interface Concept 
4.	Encrypted Concept
5.	User Access (SAML 2.0)
6.	Security – fire wall / support procedure and package

กรณี Dev แจ้งให้เปิด Server เนื่องจากมันปิดอยู่

คนที่มีสิทธิ์เปิดได้คือ พี่องุ่น พี่ปุ๋ย พี่เปรี้ยว เท่านั้น

ประโยคสนทนากับ Dev
1. ให้สอบถามก่อนว่า 
ได้มีการอนุมัติค่าใช้จ่ายแล้วหรือยัง เนื่องจากการเปิด Server ในแต่ละครั้งจะมีค่าใช้จ่าย
ในการเปิด คิดเป็นรายชั่วโมง ทางเราจะเปิดกรณีมีการขออนุมัติค่าใช้จ่ายและ 
Approve แล้วจากพี่ทิพย์เท่านั้น

2. ถ้าทาง Dev แจ้งว่าได้ทำการขออนุมัติและแอพพรูฟ ค่าใช้จ่ายจากพี่ทิพย์แล้ว
ให้ส่งอีเมลล์ ให้ทาง UAT และพวกพี่ๆ3คน เพื่อที่จะเปิดให้ได้เลย


BP Confirm : ทดสอบเฉพาะ Browser Chrome 
ไม่ทดสอบ Browser Edge / Firefox
และไม่ทดสอบใน (Tablet :Browser Chrome) 
96785500
27208193
50127206
20477472
83210886
20800581
99249220
30265756
91576822
66511583
67145120
39971466
74712853
65444665
92462565
66078283
43474804
85302173
44647820
49518792
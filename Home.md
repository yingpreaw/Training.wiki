















![S__135454753](https://github.com/yingpreaw/Training/assets/117055745/72433590-4cdd-4d1f-95b9-906073010e11)

[GLJR02_0124.zip](https://github.com/yingpreaw/Training/files/14205348/GLJR02_0124.zip)


[Data Sun as of 31012024.zip](https://github.com/yingpreaw/Training/files/14236020/Data.Sun.as.of.31012024.zip)


gastropoda1999@gmail.com

Topic ที่ยังคงค้าง รอการ UAT มีดังต่อไปนี้
R2 Owner
     👉ZFINF003 (RPA) : Mass Voucher Print Form
     👉BUSYM / BUSYY
     👉แปลง Format Textfile จาก AS400 ที่ส่งมาเป็น พ.ศ. ให้เป็น ค.ศ. เพื่อนำข้อมูลเข้า SAP

ITAS Owner
     👉หน้าจอ สำหรับเพิ่ม Supplier Book Bank <เพิ่ม Mode Upload>
     👉หน้าจอ สำหรับเพิ่ม Team Branch
     👉หน้าจอ สำหรับเพิ่ม Business Code
     👉หน้าจอ สำหรับเพิ่ม  Project Code

Re-UAT เพิ่มเติม หลังจาก Set up เครื่อง RPA ที่ Enviroment UAT เรียบร้อยแล้ว
1. การ Set up Floder ที่ Siam-file-02 ที่ใช้ในการวางไฟล์ ที่ต้องการให้น้อง BOT หยิบไป Run
2. หลักการทำงาน ของการ Auto การหยิบไฟล์ หลังจากที่ User วางไฟล์ที่ Siam-file-02 แล้ว
3. การทำงาน ตามเวลางานของ แต่ละ task ของน้อง BOT
4. การ Setup config Email หากในอนาคต มีการเปลี่ยนแปลง คนรับ เนื้อเมล์
5. การ Re-run Task น้อง BOT ต่างๆ ทั้ง กรณีที่น้อง BOT ติดงานอื่นอยู่ และ น้อง BOT กำลังว่างงาน

หมายเหตุ : ในส่วนของการ UAT ในก่อนหน้านี้ เป็นการ UAT Part Logic และ Condition ที่น้อง BOT ทำงานตาม Wficef ที่มีการให้ Requirment กันไปก่อนหน้านี้ค่ะ
ดังนั้น เพื่อความกระชับเวลา จึงให้ User ทำการ UAT ผ่าน การ Run BOT จาก เครื่อง Dev R2 มาตลอด ค่ะ


BC.Nisa 
OC.Ajchara 
CAL.4.Kannikar 
CAL.4.Kanokwan 
CAL.4.Mathulada 
CAL.4.Nattharee 
CAL.4.Wararat 
CL.Amatacity.KES 
CL.BigCAomyai 
CL.BigCChangwattana 
CL.BigCExtraHatyai.KES 
CL.BigCHuamark.KES 
CL.BigCLampang.KES 
CL.BigCLamphun.KES 
CL.BigCLopburi.KES 
CL.BigCMahachai.KES 
CL.BigCRoiet.KES 
CL.BigCSuratthani.KES 
CL.CentralBangna 
CL.CentralChangwattana.KES 
CL.CentralChiangMai 
CL.Centralkhonkaen 
CL.CentralPinklao.KES 
CL.CentralRama3.KES 
CL.CentralRamindra.KES 
CL.CentralWestGate.KES 
CL.Century.KES 
CL.ChiangmaiSahasriphum.KES 
CL.Chiangrai.KES 
CL.Fashion 
CL.Huahin.KES 
CL.Kanchanaburi.KES 
CL.LotusBuangkarn 
CL.Lotuskrabi.KES 
CL.LotusPattalung 
CL.LotusSamui 
CL.Lotussuphun.KES 
CL.Mahasarakham 
CL.MRTsukhumvitKES 
CL.Nakhonsithammarat.KES 
CL.Nakornsawan.KES 
CL.Phetchabun.KES 
CL.Rangsit.KES 
CL.Rayong.KES 
CL.RobinsonRatchaburi.KES 
CL.SaleTeam 508.ASM 
CL.Silom.KES 
CL.TheMallBangkae.KES 
CL.TheMallBangkapi.KES 
CL.TheMallNgamwongwan.KES 
CL.TopsplazaPhayao.KES 
CL.TopsPlazaPhichit 
CL.Trang.KES 
CL.Ubonratchathani.KES 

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
.xl63
	{font-family:Calibri, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72" lang=EN-US style='tab-interval:36pt'>


ADM.Pralom
--
BC.Wandee
BP.Busaya
BP.David
BP.Samai
BP.Supapornk
CAL.1.Piyachat
CAL.2.Phornphimon
CAL.3.Sanya
CAL.3.Sawitri
CAL.3.Wasan
CAL.4.Chanchira
CAL.4.Somrudee
CG.Wanwisa
CL.Apisit
CL.Arporn
CL.Jalinrat
CL.Narumol
CL.Niramol
CL.Phinyada
CL.Pichaya
CL.Preeyaporn
CL.Rungnakhon
CL.Wanich
CM.Saradetch
CP.Jirawan
CP.Vannapa
CS.Tichada
ITIP.Pornthip
ITIP.Rawat
Noda
OC.Sanchai



</body>

</html>



<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
Pralom | Piti | Pralom@easybuy.co.th
-- | -- | --
Busaya | Tun-auilee | busaya@easybuy.co.th
Supaporn | Kaewyod | SUPAPORNK@easybuy.co.th
Davit | Kaewwiset | David@easybuy.co.th
Samai | Kampon | Samai@easybuy.co.th
Piyachat | Wangvijit | piyachat@easybuy.co.th
Phornphimol | Rodtavorn | phornphimonr@easybuy.co.th
Wasan | Nuanghom | CAL.3.Wasan <wasan@easybuy.co.th>
Sanya | Tayaek | CAL.3.Sanya <Sanya@easybuy.co.th>
Sawitri | Srikhum | CAL.3.Sawitri <sawitri@easybuy.co.th>
Saradetch | Meekangvan | CM.Saradetch <Saradetch@easybuy.co.th>
Chanchira | Meeboon | CAL.4.Chanchira <chanchira@easybuy.co.th>
Arporn | Tunyaluxdeshow | Arporn@easybuy.co.th
Narumol | Prajuabklang | narumol@easybuy.co.th
Rungnakhon | Thanee | Rungnakhon@easybuy.co.th
Apisit | Mainoi | Apisit@easybuy.co.th
Niramol | Hommalai | Niramol@easybuy.co.th
Jalinrat | Komsirin | JALINRAT@easybuy.co.th
Preeyaporn | Suwansri | PreeyapornS@easybuy.co.th
Phinyada | Keawboonyarit | PHINYADA@easybuy.co.th
Wanich | Seangkul | Wanich@easybuy.co.th
Wandee | Maneerat | Wandee@easybuy.co.th
Pichaya | Thammakesorn | Pichaya@easybuy.co.th
Wanwisa | Tappipit | Wanwisa@easybuy.co.th
Vannapa | Thirasopon | Vannapa@easybuy.co.th
Jirawan | Wangchauyklang | Jirawan@easybuy.co.th
Tichada | Chinnawong | tichada@easybuy.co.th
Sanchai | Khomuang | sanchai@easybuy.co.th
Takeo | Noda | Noda@easybuy.co.th
Rawat | Tongpon | Rawat@easybuy.co.th
Pornthip | Lerkanan | Pornthip@easybuy.co.th
Somrudee | BOONPRAKHOM | somrudee@easybuy.co.th

<!--EndFragment-->
</body>
</html>Pralom	Piti	Pralom@easybuy.co.th
Busaya	Tun-auilee	busaya@easybuy.co.th
Supaporn	Kaewyod	SUPAPORNK@easybuy.co.th
Davit	Kaewwiset	David@easybuy.co.th
Samai	Kampon	Samai@easybuy.co.th
Piyachat	Wangvijit	piyachat@easybuy.co.th
Phornphimol	Rodtavorn	phornphimonr@easybuy.co.th
Wasan	Nuanghom	CAL.3.Wasan <wasan@easybuy.co.th>
Sanya	Tayaek	[CAL.3.Sanya <Sanya@easybuy.co.th>](mailto:Sanya@easybuy.co.th)
Sawitri	Srikhum	[CAL.3.Sawitri <sawitri@easybuy.co.th>](mailto:sawitri@easybuy.co.th)
Saradetch	Meekangvan	[CM.Saradetch <Saradetch@easybuy.co.th>](mailto:Saradetch@easybuy.co.th)
Chanchira	Meeboon	[CAL.4.Chanchira <chanchira@easybuy.co.th>](mailto:chanchira@easybuy.co.th)
Arporn	Tunyaluxdeshow	Arporn@easybuy.co.th
Narumol	Prajuabklang	narumol@easybuy.co.th
Rungnakhon	Thanee	Rungnakhon@easybuy.co.th
Apisit	Mainoi	Apisit@easybuy.co.th
Niramol	Hommalai	Niramol@easybuy.co.th
Jalinrat	Komsirin	JALINRAT@easybuy.co.th
Preeyaporn	Suwansri	PreeyapornS@easybuy.co.th
Phinyada	Keawboonyarit	PHINYADA@easybuy.co.th
Wanich	Seangkul	Wanich@easybuy.co.th
Wandee	Maneerat	Wandee@easybuy.co.th
Pichaya	Thammakesorn	Pichaya@easybuy.co.th
Wanwisa	Tappipit	Wanwisa@easybuy.co.th
Vannapa	Thirasopon	Vannapa@easybuy.co.th
Jirawan	Wangchauyklang	Jirawan@easybuy.co.th
Tichada	Chinnawong	tichada@easybuy.co.th
Sanchai	Khomuang	sanchai@easybuy.co.th
Takeo	Noda	Noda@easybuy.co.th
Rawat	Tongpon	[Rawat@easybuy.co.th](mailto:Rawat@easybuy.co.th)
Pornthip	Lerkanan	Pornthip@easybuy.co.th
Somrudee	BOONPRAKHOM	[somrudee@easybuy.co.th](mailto:somrudee@easybuy.co.th)     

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

[Task Robot.xlsx](https://github.com/yingpreaw/Training/files/14097512/Task.Robot.xlsx)

[ESB_Import Production users SAP IAS template_20240115.xlsx](https://github.com/yingpreaw/Training/files/14095251/ESB_Import.Production.users.SAP.IAS.template_20240115.xlsx)


กรณี ID ลูกค้าไม่ถูกต้อง
กรณี ลูกค้า Blacklist
กรณี ลูกค้า Sales Write off
กรณี ลูกค้า P-Part/Re-finance/Compromise customer
กรณี ลูกค้า Reject & Blacklist
กรณี ลูกค้า ลูกค้าไม่ผ่านเงื่อนไข Payment History

[SAP iRPA Folder Strcuture_ESB_V.1.0.pptx]
(https://github.com/yingpreaw/Training/files/14081664/SAP.iRPA.Folder.Strcuture_ESB_V.1.0.pptx)


[V1.4_ConvertFileEasyBuy.zip](https://github.com/yingpreaw/Training/files/14081561/V1.4_ConvertFileEasyBuy.zip)

[ConvertFilesEasyBuy_รอบ7.zip](https://github.com/yingpreaw/Training/files/14081201/ConvertFilesEasyBuy_.7.zip)

[Data Month.zip](https://github.com/yingpreaw/Training/files/14079965/Data.Month.zip)

https://easybuyesa.ekoapp.com/
esa plus บน web ครับ
[ConvertFilesEasyBuy.zip](https://github.com/yingpreaw/Training/files/14035578/ConvertFilesEasyBuy.zip)
[ZFINI004_ZFINI005_Test Case.xlsx](https://github.com/yingpreaw/Training/files/14035584/ZFINI004_ZFINI005_Test.Case.xlsx)


[V.1_0_0_2_EasyBuy.zip](https://github.com/yingpreaw/Training/files/14031833/V.1_0_0_2_EasyBuy.zip)



<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/p4103005/AppData/Local/Temp/2/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/p4103005/AppData/Local/Temp/2/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .24in .75in .43in;
	mso-header-margin:.31in;
	mso-footer-margin:.31in;}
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
.xl72
	{font-size:9.0pt;
	font-family:Leelawadee, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;}
.xl73
	{font-size:9.0pt;
	font-family:Leelawadee, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


หมู
--
เจ
นัท
ใบปอ
จุ้ย
มิว
มิ้ง
เมย์
แอม
โหน่ง
มิ้งค์
กอล์ฟ
เอิร์ธ
เอิร์ธ
น้ำตาล
อัยย์น่า
แก๊ป
เก๋
เอ๊ะ
แอ๊ว
ฝน
บิ๊กเอ็ม
อาย
แนน
กวาง
เรียว
แพรว
เกตุ



</body>

</html>


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/p4103005/AppData/Local/Temp/2/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/p4103005/AppData/Local/Temp/2/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .24in .75in .43in;
	mso-header-margin:.31in;
	mso-footer-margin:.31in;}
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
.xl72
	{font-size:9.0pt;
	font-family:Leelawadee, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;}
.xl73
	{font-size:9.0pt;
	font-family:Leelawadee, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


หมู
--
เจ
นัท
ใบปอ
จุ้ย
มิว
มิ้ง
เมย์
แอม
โหน่ง
มิ้งค์
กอล์ฟ
เอิร์ธ
เอิร์ธ
น้ำตาล
อัยย์น่า
แก๊ป
เก๋
เอ๊ะ
แอ๊ว
ฝน
บิ๊กเอ็ม
อาย
แนน
กวาง
เรียว
แพรว
เกตุ



</body>

</html>

[Account code ล่าสุด.xlsx](https://github.com/yingpreaw/Training/files/14008059/Account.code.xlsx)


<
[Media.xlsx](https://github.com/yingpreaw/Training/files/14004913/Media.xlsx)
html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/p4103005/AppData/Local/Temp/2/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/p4103005/AppData/Local/Temp/2/msohtmlclip1/01/clip_filelist.xml">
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
.xl63
	{font-size:9.0pt;
	font-weight:700;
	font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	background:#D9D9D9;
	mso-pattern:black none;}
.xl64
	{font-size:9.0pt;
	font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	vertical-align:top;}
.xl65
	{font-size:9.0pt;
	font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	vertical-align:top;
	background:#DDEBF7;
	mso-pattern:black none;}
.xl66
	{font-size:9.0pt;
	font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:top;
	background:#DDEBF7;
	mso-pattern:black none;}
.xl67
	{font-size:9.0pt;
	font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	vertical-align:top;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl68
	{font-size:9.0pt;
	font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:top;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


ประเภทรางวัล |  
-- | --
ขวัญใจมวลชน (1) | •	บุคลิกภาพดี เป็นที่รักใคร่   น่าเอ็นดู มีเมตตากรุณา     •	เป็นที่ชื่นชอบของเพื่อนร่วมงาน     •	มีมนุษยสัมพันธ์ที่ดี สามารถเข้ากับเพื่อนร่วมงาน เป็นที่รักใคร่     •	สามารถสื่อสารได้อย่างมีประสิทธิภาพ   สามารถสื่อสารกับเพื่อนร่วมงานได้อย่างเข้าใจและเข้าถึง     •	มีผลงานเป็นที่ประจักษ์ มีผลงานที่เป็นประโยชน์ต่อสังคม   เป็นที่ยอมรับจากเพื่อนร่วมงาน
รางวัล Guru   (ที่ปรึกษา) (1) | •	มีความรู้   ความสามารถ ประสบการณ์ในสาขาวิชาชีพที่เชี่ยวชาญ     •	เป็นผู้ให้คำปรึกษาที่ดี มีทักษะในการถ่ายทอดความรู้ ประสบการณ์   และคำแนะนำ     •	เป็นผู้ฟังที่ดี มีความเข้าใจในปัญหาของผู้อื่น     •	มีมนุษยสัมพันธ์ที่ดี สามารถเป็นที่ปรึกษาได้อย่างเข้าถึงและเป็นที่ไว้วางใจ     •	เป็นผู้ที่มีจิตสาธารณะ   มุ่งมั่นถ่ายทอดความรู้และประสบการณ์เพื่อประโยชน์ของผู้อื่น
Team Player Award   (1) | •	ทำงานเป็นทีมได้อย่างมีประสิทธิภาพ   ช่วยเหลือเกื้อกูลกัน     •	มีน้ำใจ เอื้อเฟื้อเผื่อแผ่   ช่วยเหลือเพื่อนร่วมงานโดยไม่หวังสิ่งตอบแทน     •	ยอมรับฟังความคิดเห็นของผู้อื่น ทำงานร่วมกันอย่างเป็นหนึ่งเดียว     •	แก้ปัญหาและอุปสรรคร่วมกันได้อย่างสร้างสรรค์     •	มุ่งมั่นพัฒนาตัวเองเพื่อประโยชน์ของทีม
Anti - Fragile (1) | •	ปรับตัวได้ดี   เรียนรู้และเติบโตจากประสบการณ์     •	ยืดหยุ่น ปรับตัวให้เข้ากับสถานการณ์ที่เปลี่ยนแปลง     •	มองโลกในแง่ดี มองหาโอกาสจากปัญหาและอุปสรรค     •	กล้าคิด กล้าทำ กล้ารับความเสี่ยง     •	เรียนรู้จากความผิดพลาด และพัฒนาตนเองอย่างต่อเนื่อง
รางวัลมารยาทงาม (1) | •	มีมารยาทที่ดีต่อตนเอง ผู้อื่น   และสังคม     •	รู้จักกาลเทศะ ปฏิบัติตนอย่างเหมาะสมในสถานการณ์ต่างๆ     •	มีความสุภาพอ่อนโยน ถ่อมตน มีน้ำใจ     •	มีความรับผิดชอบต่อตนเองและผู้อื่น     •	รักษาความสะอาด ความเป็นระเบียบเรียบร้อย     •	เป็นแบบอย่างที่ดีให้กับผู้อื่น



</body>

</html>



Operator@easybuy.co.th
Pongsak@easybuy.co.th
viratphon@easybuy.co.th
Pennapa@easybuy.co.th
Pisarn@mail.in

[EP5. การอนุมัติ Approver (สำหรับผู้อนุมัติเท่านั้น).pdf](https://github.com/yingpreaw/Training/files/13971487/EP5.Approver.pdf)
[EP4.การ Goods Receipt.pptx.pdf](https://github.com/yingpreaw/Training/files/13971488/EP4.Goods.Receipt.pptx.pdf)

[EP4.การ Goods Receipt.pptx.pdf](https://github.com/yingpreaw/Training/files/13971490/EP4.Goods.Receipt.pptx.pdf)
[EP2.การสร้าง PR โดยการเลือกสินค้าจาก Catalog.pptx.pdf](https://github.com/yingpreaw/Training/files/13971489/EP2.PR.Catalog.pptx.pdf)
[EP1. การจัดการหน้าจอการทำงาน CL (Add App).pptx.pdf](https://github.com/yingpreaw/Training/files/13971492/EP1.CL.Add.App.pptx.pdf)

Bigcsakaobm@easybuy.co.th	P2909016	Sunisa
Chantaburibm@easybuy.co.th	P3002004	Jenny
[EP3.การสร้าง PR โดยการเลือกสินค้าจาก Mater Data.pptx.pdf](https://github.com/yingpreaw/Training/files/13971493/EP3.PR.Mater.Data.pptx.pdf)
[EP1. การจัดการหน้าจอการทำงาน CL (Add App).pptx.pdf](https://github.com/yingpreaw/Training/files/13971496/EP1.CL.Add.App.pptx.pdf)
[EP5. การอนุมัติ Approver (สำหรับผู้อนุมัติเท่านั้น).pdf](https://github.com/yingpreaw/Training/files/13971497/EP5.Approver.pdf)
[EP3.การสร้าง PR โดยการเลือกสินค้าจาก Mater Data.pptx.pdf](https://github.com/yingpreaw/Training/files/13971494/EP3.PR.Mater.Data.pptx.pdf)
[EP5. การอนุมัติ Approver (สำหรับผู้อนุมัติเท่านั้น).pdf](https://github.com/yingpreaw/Training/files/13971499/EP5.Approver.pdf)
[EP2.การสร้าง PR โดยการเลือกสินค้าจาก Catalog.pptx.pdf](https://github.com/yingpreaw/Training/files/13971501/EP2.PR.Catalog.pptx.pdf)
[EP2.การสร้าง PR โดยการเลือกสินค้าจาก Catalog.pptx.pdf](https://github.com/yingpreaw/Training/files/13971502/EP2.PR.Catalog.pptx.pdf)
[EP2.การสร้าง PR โดยการเลือกสินค้าจาก Catalog.pptx.pdf](https://github.com/yingpreaw/Training/files/13971504/EP2.PR.Catalog.pptx.pdf)
[EP4.การ Goods Receipt.pptx.pdf](https://github.com/yingpreaw/Training/files/13971505/EP4.Goods.Receipt.pptx.pdf)
[EP1. การจัดการหน้าจอการทำงาน CL (Add App).pptx.pdf](https://github.com/yingpreaw/Training/files/13971506/EP1.CL.Add.App.pptx.pdf)
[EP1. การจัดการหน้าจอการทำงาน CL (Add App).pptx.pdf](https://github.com/yingpreaw/Training/files/13971507/EP1.CL.Add.App.pptx.pdf)
[EP4.การ Goods Receipt.pptx.pdf](https://github.com/yingpreaw/Training/files/13971508/EP4.Goods.Receipt.pptx.pdf)
[EP1. การจัดการหน้าจอการทำงาน CL (Add App).pptx.pdf](https://github.com/yingpreaw/Training/files/13971510/EP1.CL.Add.App.pptx.pdf)
[EP5. การอนุมัติ Approver (สำหรับผู้อนุมัติเท่านั้น).pdf](https://github.com/yingpreaw/Training/files/13971512/EP5.Approver.pdf)
[EP5. การอนุมัติ Approver (สำหรับผู้อนุมัติเท่านั้น).pdf](https://github.com/yingpreaw/Training/files/13971513/EP5.Approver.pdf)
[EP3.การสร้าง PR โดยการเลือกสินค้าจาก Mater Data.pptx.pdf](https://github.com/yingpreaw/Training/files/13971514/EP3.PR.Mater.Data.pptx.pdf)
[EP3.การสร้าง PR โดยการเลือกสินค้าจาก Mater Data.pptx.pdf](https://github.com/yingpreaw/Training/files/13971515/EP3.PR.Mater.Data.pptx.pdf)
[Uploading EP2.การสร้าง PR โดยการเลือกสินค้าจาก Catalog.pptx.pdf…]()
[Uploading EP4.การ Goods Receipt.pptx.pdf…]()

[EP3.การสร้าง PR โดยการเลือกสินค้าจาก Mater Data.pptx.pdf](https://github.com/yingpreaw/Training/files/13971493/EP3.PR.Mater.Data.pptx.pdf)

LotusYasothonBM@easybuy.co.th	P3307016	Jit-aree
Saraburibm@easybuy.co.th	P2609014	Rungthiwa
[Fwd_ [RPA] - Business _ 02 Manage Workflow-Error.zip](https://github.com/yingpreaw/Training/files/13948667/Fwd_.RPA.-.Business._.02.Manage.Workflow-Error.zip)

Singburibm@easybuy.co.th	P2607042	Thanitaporn 
uttaraditbm@easybuy.co.th	P2608061	Waraporn
[JV Test_BIM24 PW rollback.xlsx](https://github.com/yingpreaw/Training/files/13947699/JV.Test_BIM24.PW.rollback.xlsx)

<head>
[Fwd_ [RPA] - Completed _ 02 Manage Workflows (4).zip](https://github.com/yingpreaw/Training/files/13948233/Fwd_.RPA.-.Completed._.02.Manage.Workflows.4.zip)

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/p4103005/AppData/Local/Temp/2/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/p4103005/AppData/Local/Temp/2/msohtmlclip1/01/clip_filelist.xml">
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
	{padding:0px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:#0563C1;
	text-decoration:underline;
	text-underline-style:single;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;}
-->
</style>
</head>

<body link="#0563C1" vlink="#0563C1">


Bigcsakaobm@easybuy.co.th | P2909016 | Sunisa
-- | -- | --
Chantaburibm@easybuy.co.th | P3002004 | Jenny
LotusYasothonBM@easybuy.co.th | P3307016 | Jit-aree
Saraburibm@easybuy.co.th | P2609014 | Rungthiwa
Singburibm@easybuy.co.th | P2607042 | Thanitaporn
uttaraditbm@easybuy.co.th | P2608061 | Waraporn



</body>

</html>


รหัสพนักงานที่พบปัญหา
P3804016
P3505029
P2504049
P3605114
[ESB-WRICEF Plan V1.1.xlsx](https://github.com/yingpreaw/Training/files/13946667/ESB-WRICEF.Plan.V1.1.xlsx)

P3209039
p3805034
P3810004
P2609014
P3307017
P3405015
P2909016
P2607042
P2808025
P3609016
P3608013
P3605125
P3208019
P3206002
P2805070
P3307016
P2502031
P3912012
P3806003
P3002004
P3705029
P3506013
P3006016
P3306010
P3307026
P3208043
P2605044
P3602014
P2608061
P3711019
P3806040
P2809052



1. AC.kanjana
2. AC.LaphatradaS
3. AC.SUKANYASO
4. AC.Chattraree
5. PATAMAPORN
6. AC.Supalak
7. AC.siriratt
8. AC.Kirana
9. FN.Ruthairat
10. FN.JARUNET
11. FN.Chalida
12. FN.anoma
13. FN.PATTAMAW
14. FN.Paleerat
15. FN.Rattikarn
16. FN.Sumran
17. ADM.mallika
18. ADM.SOMRITHAIS
19. ADM.Nutsara
20. ADM.Veerapat
21. ADM.Thanyarat
22. ADM.MALIKAW
23. ADM.Natthicha
24. ADM.Wannisat
25. ADM.Kantimaw
26. ADM.NANPORN
27. ADM.ORANAT
28. ADM.Piyawan
29. ADM.Saengphen


AC.Benjamas
AC.Jarujan
AC.RattanapornS
AC.JIRAPORN
AC.SIRILUCKJ
AC.Wilawana
AC.Thantita
AC.Varaporn
AC.Chonlada
FN.Tanyanan
ADM.Jaruwan
ADM.Thipratree
ADM.Theerayut
💕Recheck โดย BC		
🎯Umay+ App		
DF-0021 หน้ายืนยันตัวตน ios กับ Android จัด Layout ไม่เหมือนกัน

🎯Umay+ App (Andriod)		
DF-0083 ตรวจสอบกรณียังไม่เปิดใช้งาน Internet : เมื่อกดเมนู สินเชื่อผ่อนชำระ ระบบจะแสดง Popup ""กรุณาปิด Wi-Fi และเปลี่ยนไปใช้งาน 3G/4G 2. กดปุ่ม ตกลง แต่เล่นแล้ว ระบบขึ้นว่า ขออภัยค่ะ ระบบไม่สามารถทำรายการได้ในขณะนี้ กรุณาลองอีกครั้ง (ปุ่ม ตกลง) ซึ่งไม่ตรงกัน
DF-0084 ตรวจสอบกรณีใช้งาน Internet ด้วย Wifi : เมื่อกดเมนู สินเชื่อผ่อนชำระ ระบบจะแสดง Popup ""กรุณาปิด Wi-Fi และเปลี่ยนไปใช้งาน 3G/4G 2. กดปุ่ม ตกลง แต่เล่นแล้ว ไม่มีปุ่มตกลง มีแต่ปุ่ม (ยกเลิก/ตั้งค่า)"

🎯UMAY+ APP IOS		
DF-0022 ทำรายการผ่อนสินค้า Vendor  Summit Queen มาถึงหน้า กรอกรายละเอียดราคา กรอกข้อมูลเสร็จแล้วกดปุ่มถัดไป ระบบฟ้องข้อความ "ขออภัยค่ะ ระบบเกิดข้อผิดพลาดไม่สามารถทำรายการได้ในขณะนี้" 
DF-0031 ID 1663446630018 ทำการผ่อนสินค้าผ่าน Siam TV กรอกรายละเอียดราคา กดถัดไป ระบบแสดงข้อความ "ขออภัยค่ะ ไม่สามารถทำรายการได้ เนื่องจากคุณสมบัติของท่านไม่ผ่านเงื่อนไขของทางร้านค้า"
DF-0071 หน้ากรอกรายละเอียดราคา Vender Power Buy ไม่แสดงยอดกู้ขั้นต่ำ แสดงแค่ *
DF-0087 หน้ายืนยันรับสินค้า แสดง QR Code สำหรับเจ้าหน้าที่ กรณีร้านค้าทำการสแกน QR Code แล้วไม่กดยืนยันการส่งมอบสินค้า แต่ทำการกด ยืนยันใน Umay+ App สามารถทำรายการสำเร็จได้ กรณีนี้ถูกต้องหรือไม่ หรือควรเช็คว่ามีการกดส่งมอบสินค้าก่อนจึงจะสามารถกด ยืนยันใน Umay+ App ได้	
DF-0104 ID 3119900012750 ผ่อนสินค้ากับ The mall ทำการเลือกสินค้าจากช่อง Dropdown list เลือกประเภทสินค้า Mobile Phone, ยี่ห้อ Samsung, รุ่น Mobile Phone Samsung ดอกเบี้ย 1.30 ,ระยะเวลาผ่อน 10 กดถัดไป ใส่ราคาเงินสด 8900 กด ถัดไป ระบบฟ้อง "ขออภัยค่ะ ไม่สามารถทำรายการได้ เนื่องจากคุณสมบัติของท่านไม่ผ่านเงื่อนไขของทางร้านค้า"

💕Recheck โดย BP		
🎯Umay+ App (Andriod)		
DF-0090 หน้าจอ Scan QR Code ร้านค้า เมื่อ Scan QR Code สำเร็จ ระบบไม่ดึงรหัสร้านค้าแสดง แต่เด้งไปหน้าถัดไปเลยระบบต้องแสดงรหัสร้านค้าแล้วให้ลูกค้ากด ""ถัดไป"""
		
💕Recheck โดย CM		
🎯Call sceen		
DF-0038 IL สญ.4722-932-154010928 เคสนี้บนระบบ CallScreen ไม่แสดงชื่อที่คอลัมภ์ Product Name เทียบระบบ AS400 แสดง Product Name DIGITAL CAMERA II LAVA TEST 20200724 TEST
		
💕Recheck โดย OC		
🎯MB		
DF-0006 ID 1663455980018  >> ยืนยันตัวตนที่ตู้ AIS KIOSK เรียบร้อย โดยเปิดค้างหน้าจอ (IOS) ระบบไม่แสดง pop up "ยืนยันตัวตนสำเร็จ ท่านยืนยันตัวตนเรียบร้อยแล้ว กรุณาคลิกทำรายการต่อ" ยังคงแสดงเป็นหน้าเดิม
DF-0007 ID 1663455980018 >> เลือก vender 010136680014 : POWER BUY CO.,LTD. [HQ]>> กรอกรายลเอียดราสินค้า 6000 บาท ระบบ pop up ไม่สามารถทำรายการได้
		
🎯Umay+ App (Andriod)		
DF-0041 หน้า E-consent NCB ' 2.    ผู้ให้ความยินยอมอาจส่งผ่านความยินยอม... '  วรรคมากกว่าข้ออื่น
DF-0042 หน้า E-consent NCB wording ' ..เป็นหลักฐานในการให้ความยินยอมด้วยตนเองของข้าพเจ้าเช่นเดียวกันอนึ่ง   ก่อนให้ความยินยอม.. ' เว้นวรรคไม่ถูกต้อง ทำให้อ่านไม่เข้าใจ
DF-0043 หน้า E-consent NCB ประเภทสินเชื่อ / ช่องทางที่ทำรายการ wording แสดงไม่ตรงกับใน BRD
DF-0046 cont no. 4722932154013130 กรณีร้านค้ากดไม่ส่งมอบสินค้า แต่หน้า QR Code ของลูกค้าแสดงข้อความ ทำรายการสำเร็จ ตรวจสอบในระบบ AS400 cont. ถูก terminate
DF-0054 หน้า รายละเอียดสัญญา >> ส่วนของร้านค้า (Vender) แสดงค่างวดไม่ถูกต้อง  ที่ถูกต้องจะต้องแสดงเหมือนที่หน้าจอของลูกค้า
DF-0055 หน้า รายละเอียดสัญญา >> หน้าจอของลูกค้าไม่แสดงหน่วยเลย แต่หน้าจอของร้านค้ามีหน่วยแสดง เช่น 8. อัตราดอกเบี้ย 0.98 %   9.ระยะเวลา(จำนวนงวด) 12 เดือน เป็นต้น ควรจะแสดงเหมือนกันหรือไม่
DF-0058 สอถามค่ะ  หน้ารายละเอียดสัญญา >> ส่วนของร้านค้า ต้องตรวจสอบจากหน้าไหนคะ เนื่องจากใน BRD  แสดงไม่เหมือนกัน

🎯Umay+ App (Android)		
DF-0032 ID 1663419900018 (Android) หน้ายืนยันตัวตน [Transaction Ref:] ไม่แสดง code
DF-0066 ID 1821453359568 >> ยืนยันตัวตน Ref : ไม่แสดงเลข code
DF-0067 Vendor >> 010136680014 : POWER BUY CO.,LTD. [HQ] หน้ากรอกรายละเอียดราคา ล่างสุดไม่แสดง wording ของราคา  ' ตั้งแต่ ...ถึง ....'
DF-0068 อ้างอิง DF-0007 ตรวจสอบใหม่ >> ID 1663455980018    >> ยืนยันตัวตนที่ตู้ AIS KIOSK เรียบร้อย โดยเปิดค้างหน้าจอ ระบบไม่แสดง pop up "ยืนยันตัวตนสำเร็จ ท่านยืนยันตัวตนเรียบร้อยแล้ว กรุณาคลิกทำรายการต่อ" ยังคงแสดงเป็นหน้าเดิม

🔥F-0001	เพิ่มเมนู “สินเชื่อผ่อนชำระ” ที่ Mobile Application	
✅️ ทดสอบผ่านแล้ว 41.5.5% 👉IOS 23% 👉Android 60%

🔥F-0002	สร้างหน้าจอ Term & Condition [IL]
✅️ ทดสอบผ่านแล้ว 50% 👉IOS 45%👉Android 55%

🔥F-0003	สร้างหน้าจอ Term & Condition [NDID]
✅️ ทดสอบผ่านแล้ว 50.5% 👉IOS 63%👉Android 38%

🔥F-0004	สร้างหน้าจอของขั้นตอนการยืนยันตัวตน NDID
✅️ ทดสอบผ่านแล้ว 67% 👉IOS 67%👉Android 67%	

🔥F-0005	สร้างหน้าจอขั้นตอนการตรวจสอบข้อมูลบัตรประจำตัวประชาชนกับ DOPA
✅️ ทดสอบผ่านแล้ว 41.5.5% 👉IOS 67%👉Android 71.5%	

🔥F-0006	สร้างหน้าจอ Scan QR Code ร้านค้า หรือกรอกรหัสร้านค้า
✅️ ทดสอบผ่านแล้ว 58.5% 👉IOS 67%👉Android 50%

🔥F-0007	สร้างหน้าจอ Scan QR Code สินค้าและโปรโมชั่นหรือกรอกรายละเอียดสินค้าและโปรโมชั่น
✅️ ทดสอบผ่านแล้ว 10% 👉IOS 13%👉Android 7%

🔥F-0008	สร้างหน้าจอกรอกรายละเอียดราคา
✅️ ทดสอบผ่านแล้ว 21% 👉IOS 18%👉Android 24%

🔥F-0009	สร้างหน้าจอ E-Credit Model, E-Signature, E-Consent NCB
✅️ ทดสอบผ่านแล้ว 72% 👉IOS 88%👉Android 56%

🔥F-0010	ระบบตรวจสอบเงื่อนไขต่างๆ ในการร้องขอเปิดสัญญา IL หลังจากทำการ Confirm OTP ถูกต้องแล้ว
✅️ ทดสอบผ่านแล้ว 0% 👉IOS 0% 👉Android 0%

🔥F-0011	สร้างหน้าจอรายละเอียดสัญญาสินเชื่อผ่อนชำระ
✅️ ทดสอบผ่านแล้ว 0% 👉IOS 0% 👉Android 0%

🔥F-0012	สร้างหน้าจอ รายละเอียดสัญญา สำหรับร้านค้า เพื่อเปิดดูผ่านช่องทาง Web Site ใน Mobile App
✅️ ทดสอบผ่านแล้ว 6.5% 👉IOS 13% 👉Android 0%

🔥F-0013	สร้างหน้าจอ Report ที่ระบบ IL System โดยระบุให้อยู่ใน REPORT & INQUIRY Report IL Mobile
❌ ยังไม่ส่งเข้า UAT

🔥F-0014	Report  ที่เกี่ยวข้อง
✅️ ทดสอบผ่านแล้ว 3%
[ESB_User_list_Test_System_20240112.xlsx](https://github.com/yingpreaw/Training/files/13914975/ESB_User_list_Test_System_20240112.xlsx)

Ms. Sathanee Assavasiramanee	P2512018	ITIP.Sathanee	81567	172.24.247.140	องุ่น	086-563-7898	sathanee@easybuy.co.th
Ms. Charunee Sae-lim	P3511020	ITIP.Charunee	81563	172.24.247.220	ปุ๋ย	063-593-6242	charunee_saelim@hotmail.com
Ms. Chutima Plengsri	P4103005	ITIP.Chutima	81518	172.24.247.153	เปรี้ยว	062-496-4662	iiichutimaiii@gmail.com
Mr. Ratchanon Jumpa	P4111010	ITIP.Ratchanon	81569	172.24.247.66	เตริ๊ด	099-971-8019	sharamakab@gmail.com

[JV Test_BIM07 IL.xlsx](https://github.com/yingpreaw/Training/files/13911295/JV.Test_BIM07.IL.xlsx)

กลุ่ม 1
✨ณพงศ์
🌷แนน   

กลุ่ม 2
🌷พี่ปุ๋ย
🎯 เก๋
👻เม

กลุ่ม 3
[ESB-UAT_WRICEF_V1.1_20240112.xlsx](https://github.com/yingpreaw/Training/files/13911023/ESB-UAT_WRICEF_V1.1_20240112.xlsx)

✨ฝน
💕ฉัตรกฤษ

กลุ่ม 4
🏡อาย

กลุ่ม 5
🎯 มิ้ง   
✨เรียว


กลุ่ม 6
✅พี่องุ่น 
💕แอม
👻โหน่ง 

กลุ่ม 7
🧁กอล์ฟ
🧁น้องเอิท
✨เจ

กลุ่ม 8
🎯 พี่บัติ

กลุ่ม 9
🏡เอ๊ะ

กลุ่ม 10
✅พี่เปรี้ยว 
🎯 จุ้ย 

กลุ่ม 11
👻นัท
✨มิว  

กลุ่ม 12
🌷ใบปอ 

กลุ่ม 13
🏡พี่หมู
🌷พี่มิ้งค์ 
🏡เกด
🏡อัยย์น่า 

กลุ่ม 14
👻เติร์ก
💕น้ำตาล
💕เอิท

กลุ่ม 15
💕พี่กิต

กลุ่ม 16
🎯 พี่กวาง
🧁บิ๊กเอ็ม




@ITI.Pornthip @ITI.Kanuengnuch @ITI.Sarocha  พี่ทิพย์ พี่อุ้ม และ พี่โบว์ค่ะ เนื่องจาก Project New Accounting (SAP) จะ Golive 05.02.2024 นี้
🔥มีเมล์ประกาศจาก พี่ชิง (AC.Benjamas) 28.12.2023 ⏰️เวลา 11:26 น.
✅️ ประกาศ Plan Cut-over activities ทั้งหมด ให้ทุกฝ่ายรับทราบตามนี้ค่ะ
   👉Last Day PR [12.01.2024]
   👉Last Day PO [19.01.2024]
   👉Last Day GR [25.01.2024]
   👉Last Day INV [29.01.2024]
	- Last Day Payment [30.01.2024]
✅️ รายละเอียดข้อมูลเพิ่มเติม หลังจาก ❌ปิดระบบ Purchase System จะต้องดำเนินการต่ออย่างไร❓️
   1️⃣.กรณีแจ้ง GR และ วางบิลภายในวันที่ 25 มกราคม  จะชำระเงินตามปกติหรือไม่ ‼️
      👉ตอบ ชำระตามรอบปกติตามเครดิตเทอม ทุกวันที่ 10  / 20  / 30  ของเดือน
   2️⃣.หากผู้ขายมาวางบิลในช่วงหลังวันที่ 25 มกราคม  แต่ไม่สามารถ GR ในระบบได้ ในช่วงดังกล่าวได้  จะชำระเงินเมื่อไร‼️
      👉ตอบ ขอให้แจ้ง GR  อีกครั้งในวันที่ 5 กุมภาพันธ์ โดยจะได้รับชำระเงินในวันที่ 29 กุมภาพันธ์ 
   3️⃣.กรณีที่มีการรับสินค้าในช่วงที่ปิดรับ Goods receive แล้ว  แต่ต้องการให้บันทึกค่าใช้จ่ายในเดือนมกราคม ต้องทำอย่างไร‼️
      👉ตอบ ให้แจ้งบัญชีเพื่อบันทึกเป็นค่าใช้จ่ายในเดือนมกราคม  โดยจะทำ GR ในวันที่ 5 กุมภาพันธ์เป็นต้นไป 
   4️⃣.ถ้าต้องการออก PO ด่วน เพื่อยืนยันการสั่งซื้อ ต้องทำอย่างไร‼️
      👉ตอบ ให้ผู้มีอำนาจการอนุมัติตามสายงาน (อ้างอิง Company authorize rule / Delegation) ยืนยันการสั่งซื้อในใบเสนอราคา และ ยืนยันการสั่งซื้อก่อนได้ หลังจากเปิดระบบ จึงค่อยส่ง PR และแนบเอกสารตามกระบวนการปกติ   
   5️⃣.กรณีต้องการให้จ่ายเงินด่วนในช่วงเวลาที่ไม่มี PR, PO  อ้างอิง ต้องทำอย่างไร‼️
      👉ตอบ สามารถเบิกผ่าน  Outside Payment / irregular  เพื่อร้องขอให้บัญชีจ่ายเงินตามคำขอ 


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
👉⏰️💡🔊‼️❓️1️⃣2️⃣3️⃣4️⃣5️⃣6️⃣7️⃣8️⃣9️⃣🔟
🔥มีเมล์ประกาศจาก พี่ชิง (AC.Benjamas) 28.12.2023 ⏰️เวลา 11:26 น.
✅️ Announcement Cut-over activities 
   👉Last Day PR [12.01.2024]
   👉Last Day PO [19.01.2024]
   👉Last Day GR [25.01.2024]
   👉Last Day INV [29.01.2024]
	- Last Day Payment [30.01.2024]
✅️ รายละเอียดข้อมูลเพิ่มเติม หลังจาก ❌ปิดระบบ Purchase System จะต้องดำเนินการต่ออย่างไร❓️
   1️⃣.กรณีแจ้ง GR และ วางบิลภายในวันที่ 25 มกราคม  จะชำระเงินตามปกติหรือไม่ ‼️
      👉ตอบ ชำระตามรอบปกติตามเครดิตเทอม ทุกวันที่ 10  / 20  / 30  ของเดือน
   2️⃣.หากผู้ขายมาวางบิลในช่วงหลังวันที่ 25 มกราคม  แต่ไม่สามารถ GR ในระบบได้ ในช่วงดังกล่าวได้  จะชำระเงินเมื่อไร‼️
      👉ตอบ ขอให้แจ้ง GR  อีกครั้งในวันที่ 5 กุมภาพันธ์ โดยจะได้รับชำระเงินในวันที่ 29 กุมภาพันธ์ 
   3️⃣.กรณีที่มีการรับสินค้าในช่วงที่ปิดรับ Goods receive แล้ว  แต่ต้องการให้บันทึกค่าใช้จ่ายในเดือนมกราคม ต้องทำอย่างไร‼️
      👉ตอบ ให้แจ้งบัญชีเพื่อบันทึกเป็นค่าใช้จ่ายในเดือนมกราคม  โดยจะทำ GR ในวันที่ 5 กุมภาพันธ์เป็นต้นไป 
   4️⃣.ถ้าต้องการออก PO ด่วน เพื่อยืนยันการสั่งซื้อ ต้องทำอย่างไร‼️
      👉ตอบ ให้ผู้มีอำนาจการอนุมัติตามสายงาน (อ้างอิง Company authorize rule / Delegation) ยืนยันการสั่งซื้อในใบเสนอราคา และ ยืนยันการสั่งซื้อก่อนได้ หลังจากเปิดระบบ จึงค่อยส่ง PR และแนบเอกสารตามกระบวนการปกติ   
   5️⃣.กรณีต้องการให้จ่ายเงินด่วนในช่วงเวลาที่ไม่มี PR, PO  อ้างอิง ต้องทำอย่างไร‼️
      👉ตอบ สามารถเบิกผ่าน  Outside Payment / irregular  เพื่อร้องขอให้บัญชีจ่ายเงินตามคำขอ  


Update Progress
🔥F-0001	เพิ่มเมนู “สินเชื่อผ่อนชำระ” ที่ Mobile Application		-	
✅️ ทดสอบผ่านแล้ว 41.5.5%  👉IOS 23% 👉Android 60%
🔥F-0002	สร้างหน้าจอ Term & Condition [IL]	50%	-	IOS 45%
✅️ ทดสอบ Android 55%
🔥F-0003	สร้างหน้าจอ Term & Condition [NDID]	50.5%	-	IOS 63%
✅️ ทดสอบ Android 38%
🔥F-0004	สร้างหน้าจอของขั้นตอนการยืนยันตัวตน NDID	67%	-	IOS 67%
✅️ ทดสอบ Android 67%
🔥F-0005	สร้างหน้าจอขั้นตอนการตรวจสอบข้อมูลบัตรประจำตัวประชาชนกับ DOPA	71.5%	-	IOS 67%
-	Android 76%
🔥F-0006	สร้างหน้าจอ Scan QR Code ร้านค้า หรือกรอกรหัสร้านค้า	58.5%	-	IOS 67%
-	Android 50%
🔥F-0007	สร้างหน้าจอ Scan QR Code สินค้าและโปรโมชั่นหรือกรอกรายละเอียดสินค้าและโปรโมชั่น	10%	-	IOS 13%
-	Android 7%
🔥F-0008	สร้างหน้าจอกรอกรายละเอียดราคา	21%	-	IOS 18%
-	Android 24%
🔥F-0009	สร้างหน้าจอ E-Credit Model, E-Signature, E-Consent NCB 	72%	-	IOS 88%
-	Android 56%
🔥F-0010	ระบบตรวจสอบเงื่อนไขต่างๆ ในการร้องขอเปิดสัญญา IL หลังจากทำการ Confirm OTP ถูกต้องแล้ว	0%	-	IOS 0%
-	Android 0%
🔥F-0011	สร้างหน้าจอรายละเอียดสัญญาสินเชื่อผ่อนชำระ	0%	-	IOS 0%
-	Android 0%
🔥F-0012	สร้างหน้าจอ รายละเอียดสัญญา สำหรับร้านค้า เพื่อเปิดดูผ่านช่องทาง Web Site ใน Mobile App	6.5%	-	IOS 13%
✅️ ทดสอบ Android 0%
🔥F-0013	สร้างหน้าจอ Report ที่ระบบ IL System โดยระบุให้อยู่ใน REPORT & INQUIRY Report IL Mobile	0%	-	ยังไม่ส่งเข้า UAT
🔥F-0014	Report  ที่เกี่ยวข้อง	3%	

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
✅️ ทดสอบผ่านแล้ว 70%[Bigcsakaobm@easybuy.co.th](mailto:Bigcsakaobm@easybuy.co.th)	P2909016	Sunisa
Chantaburibm@easybuy.co.th	P3002004	Jenny
LotusYasothonBM@easybuy.co.th	P3307016	Jit-aree
Saraburibm@easybuy.co.th	P2609014	Rungthiwa
Singburibm@easybuy.co.th	P2607042	Thanitaporn 
uttaraditbm@easybuy.co.th	P2608061	WarapornSUPAPORNK@easybuy.co.th
piyachat@easybuy.co.th
phornphimonr@easybuy.co.th
[CAL.3.Sawitri <sawitri@easybuy.co.th>](mailto:sawitri@easybuy.co.th)
[CM.Saradetch <Saradetch@easybuy.co.th>](mailto:Saradetch@easybuy.co.th)
[CAL.4.Chanchira <chanchira@easybuy.co.th>](mailto:chanchira@easybuy.co.th)
Vannapa@easybuy.co.th
Jirawan@easybuy.co.th
Noda@easybuy.co.th
[Rawat@easybuy.co.th](mailto:Rawat@easybuy.co.th)
[somrudee@easybuy.co.th](mailto:somrudee@easybuy.co.th)<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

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
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


BC.Nisa
--
OC.Ajchara
CAL.4.Kannikar
CAL.4.Kanokwan
CAL.4.Mathulada
CAL.4.Nattharee
CAL.4.Wararat
CL.Amatacity.KES
CL.BigCAomyai
CL.BigCChangwattana
CL.BigCExtraHatyai.KES
CL.BigCHuamark.KES
CL.BigCLampang.KES
CL.BigCLamphun.KES
CL.BigCLopburi.KES
CL.BigCMahachai.KES
CL.BigCRoiet.KES
CL.BigCSuratthani.KES
CL.CentralBangna
CL.CentralChangwattana.KES
CL.CentralChiangMai
CL.Centralkhonkaen
CL.CentralPinklao.KES
CL.CentralRama3.KES
CL.CentralRamindra.KES
CL.CentralWestGate.KES
CL.Century.KES
CL.ChiangmaiSahasriphum.KES
CL.Chiangrai.KES
CL.Fashion
CL.Huahin.KES
CL.Kanchanaburi.KES
CL.LotusBuangkarn
CL.Lotuskrabi.KES
CL.LotusPattalung
CL.LotusSamui
CL.Lotussuphun.KES
CL.Mahasarakham
CL.MRTsukhumvitKES
CL.Nakhonsithammarat.KES
CL.Nakornsawan.KES
CL.Phetchabun.KES
CL.Rangsit.KES
CL.Rayong.KES
CL.RobinsonRatchaburi.KES
CL.SaleTeam 508.ASM
CL.Silom.KES
CL.TheMallBangkae.KES
CL.TheMallBangkapi.KES
CL.TheMallNgamwongwan.KES
CL.TopsplazaPhayao.KES
CL.TopsPlazaPhichit
CL.Trang.KES
CL.Ubonratchathani.KES
OC.Ajchara



</body>

</html>

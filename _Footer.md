 <html xmlns:v="urn:schemas-microsoft-com:vml"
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
.xl64
	{font-size:10.0pt;
	font-family:Leelawadee, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:none;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl65
	{font-size:10.0pt;
	font-family:Leelawadee, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:none;
	border-bottom:none;
	border-left:1.0pt solid windowtext;}
.xl66
	{font-size:10.0pt;
	font-family:Leelawadee, sans-serif;
	mso-font-charset:0;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



1.กรณี Chat Bot ไม่สามารถตอบคำถามลูกค้าได้ [Flow   ตาม F-0001/F-0002]
--
2.กรณีลูกค้าเลือก   Menu ติดต่อแอดมินจาก Flow Chatbot [Flow ตาม F-0001/F-0002]
3.พิมพ์ Keyword   ที่ตรงกับ Menu ติดต่อแอดมิน [Flow ตาม F-0001/F-0002]
 
·           เมื่อเข้าสู่ ติดต่อแอดมิน ให้ระบบสามารถตรวจสอบเวลาปัจจุบัน เพื่อแสดง   Flow
·           เมื่อลูกค้าเลือกลูกค้าสมาชิก และกรอกข้อมูล ระบบนำ ID No.   ไปตรวจสอบกับข้อมูลในระบบ EASY BUY และสามารถแสดงผลการตรวจสอบ
·           หาก ID No. ที่ลูกค้ากรอกเป็น ลูกค้าสมาชิก ระบบจะส่ง OTP   ไปยังเบอร์โทรศัพท์มือถือ ของลูกค้า
·           ระบบสามารถตรวจสอบ OTP ที่ลูกค้ากรอก กับ OTP ที่ส่งไปหา ว่าผ่าน หรือไม่ผ่าน   การ KYC
·           หากลูกค้าเลือก ลูกค้าสมาชิก / KYC ผ่าน OTP ผ่าน ระบบส่งเคส และนำข้อมูลไ ID No   ไปแสดงที่ Zanroo Desk ได้
·           กรณีลูกค้าใหม่ ระบบสามารถให้ลูกค้ากรอกข้อมูล เบอร์โทรศัพท์ / ชื่อ   และนำข้อมูลไปแสดงที่ Zanroo Desk ได้
·           Flow สำหรับลูกค้าที่ติดต่อแอดมิน, verify ลูกค้าสมาชิก, กรอกข้อมูลลูกค้าใหม่,   KYC ผ่าน OTP ตามไฟล์
·           กรณีลูกค้า ไม่ตอบกลับพนักงานเกิน 5 นาที ให้ระบบขึ้น Countdown   โดยหน้าจอแสดงข้อความ
“ไม่ทราบว่าลูกค้ายังอยู่ในการสนทนาหรือไม่คะ”   และแสดงปุ่มตอบกลับพนักงาน และระยะเวลาที่ Countdown คือ 5 นาที   หากยังไม่ครบเวลา 5 นาที และลูกค้าคลิกที่ปุ่ม ตอบกลับพนักงาน   ลูกค้าจะกลับเข้าสู่ห้องแชทเพื่อพูดคุยกับพนักงานเหมือนเดิม
·           แต่หากเมื่อครบ 5 นาที และลูกค้าไม่ได้คลิกที่ปุ่ม ตอบกลับพนักงาน จะถือว่า   Ticket  นี้ เสร็จสิ้น และหน้าจอจะแสดง Meaasge “สิ้นสุดการสนทนา”   และแสดงปุ่มเริ่มต้นสนทนาใหม่ เมื่อลูกค้าคลิกที่ปุ่ม เริ่มต้นสนทนาใหม่   ลูกค้าจะกลับเข้าสู่ห้องแชทเพื่อพูดคุย BOT
·           กรณีลูกค้ากดกากบาท เพื่อจบการสนทนา ให้ระบบขึ้น Pop up แสดง Message   “คุณต้องการจบการสนทนาหรือไม่”
หากลูกค้ากดปุ่ม   ใม่ >> ลูกค้าจะกลับเข้าสู่ห้องแชทเพื่อพูดคุยกับพนักงานเหมือนเดิม
หากลูกค้ากดปุ่ม   ใช่ >> ลูกค้าจะกลับเข้าสู่ห้องแชทเพื่อพูดคุย BOT
เงื่อนไขการเก็บ   Cookie และการเก็บ History Chat ทั้งหมด
- หลังจากปิด   tab/browser/pc หากน้อยกว่า 5 นาที จะยังไม่ล้าง Cookie และ History Chat   ทั้งหมด
- หลังจากปิด   tab/browser/pc ครบเวลา 5 นาที จะล้าง Cookie และ History Chat ทั้งหมด



</body>

</html>

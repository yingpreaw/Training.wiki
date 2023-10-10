Welcome to the Training wiki!


[91576_RetentionData10Years_ApplicationDiagram_V1.zip
[ESB_BBD_MM_Blueprint_V3.0_20230918.docx](https://github.com/yingpreaw/Training/files/12645949/ESB_BBD_MM_Blueprint_V3.0_20230918.docx)
](https://github.com/yingpreaw/Training/files/11865292/91576_RetentionData10Years_ApplicationDiagram_V1.zip)

SELECT DISTINCT a.*, b.*, c.*, d.*, e.*
FROM CustomerDB01.CustomerInfo.CustomerGeneral a
JOIN BusinessDB01.DreamPlus.CustomerMap b on a.CISNumber = b.CSN
JOIN BusinessDB01.ContractInfo.ContractCardRL c on a.ID = c.CustID
JOIN BusinessDB01.ContractInfo.ContractGeneral d on c.CustID = d.CustID
JOIN BusinessDB01.ContractInfo.ContractMovement e on d.CustID = e.CustID
where b.csn LIKE '66%'
and b.csn = '66000863'
and DreamPlusNumber IS NOT NULL
--and CustNo != '0'
and d.BranchID in ('1','932')
--ORDER BY CSN DESC;
ORDER BY CSN asc;

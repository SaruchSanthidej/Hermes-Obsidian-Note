
WITH Mat_spec AS (

SELECT

array_join(collect_list(ComCode), ', ') AS ComCode,

MatNo,

MatDesc,

array_join(collect_list(Plant), ', ') AS Plant,

MAX(MovingPrice) AS MovingPrice,

ValType,

ExtMatGrp,

YEAR(MIN(CreateDate)) AS CreateYear,

MAX(CASE WHEN UPPER(CAST(IsInsurance AS STRING))

IN ('1','Y','X','TRUE','YES') THEN 'Y' ELSE 'N' END) AS IsInsurance,

MIN(CASE

WHEN ComCode LIKE '%1050%' OR ComCode LIKE '%0790%' THEN 1

WHEN ComCode LIKE '%5260%' OR ComCode LIKE '%7790%' THEN 2

WHEN ComCode LIKE '%0100%' OR ComCode LIKE '%2220%'

OR ComCode LIKE '%6140%' THEN 3

WHEN ComCode LIKE '%0470%' THEN 4

WHEN ComCode LIKE '%7850%' THEN 5

ELSE 6

END) AS BU_Rank

FROM chemext_chemlakedb.sparepartmgmt.vmatspec

WHERE MatType IN ('03','06','07','31')

AND ValType = 'BLANK'

AND StorageLoc = 'SP'

AND Plant <> 'GU2S'

GROUP BY MatNo, MatDesc, ValType, ExtMatGrp

),

  

LeadTime AS (

SELECT

MatNo,

COALESCE(CAST(AVG(DATEDIFF(GRInvoicePostingDate, PODate)) AS INT), 0) AS AverageLeadTime_Days,

array_join(

transform(

array_sort(collect_list(struct(PODate AS k,

CAST(DATEDIFF(GRInvoicePostingDate, PODate) AS STRING) AS v))),

x -> x.v),

',') AS LeadTimes_Days,

array_join(

transform(

array_sort(collect_list(struct(PODate AS k, CAST(PONumber AS STRING) AS v))),

x -> x.v),

',') AS PONumber_Concated,

MAX(CASE WHEN rn = 1 THEN VendorNumber END) AS LatestVendor

FROM (

SELECT MaterialNumber AS MatNo, PODate, GRInvoicePostingDate, PONumber, VendorNumber,

ROW_NUMBER() OVER (PARTITION BY MaterialNumber ORDER BY PODate DESC) AS rn

FROM chemext_chemlakedb.sparepartmgmt.vchembi_fct_prpo

WHERE PODate IS NOT NULL AND GRInvoicePostingDate IS NOT NULL

) s

GROUP BY MatNo

),

  

YearlyUsage AS (

SELECT

MatNo,

`Year`,

(SUM(COALESCE(Qty, 0)) * -1) AS TotalQty,

COUNT(*) AS MovementCount

FROM chemext_chemlakedb.sparepartmgmt.vmovement

WHERE MovementType IN ('201','202','261','262','971','972','251')

AND MatType IN ('03','06','07','31')

AND StorageLoc = 'SP'

GROUP BY MatNo, `Year`

),

  

Movement_sum AS (

SELECT

mspec.MatNo,

mspec.MatDesc,

mspec.CreateYear,

  

CONCAT('[',

CAST(SUM(CASE WHEN `Year` = 2014 THEN TotalQty ELSE 0 END) AS INT), ', ',

CAST(SUM(CASE WHEN `Year` = 2015 THEN TotalQty ELSE 0 END) AS INT), ', ',

CAST(SUM(CASE WHEN `Year` = 2016 THEN TotalQty ELSE 0 END) AS INT), ', ',

CAST(SUM(CASE WHEN `Year` = 2017 THEN TotalQty ELSE 0 END) AS INT), ', ',

CAST(SUM(CASE WHEN `Year` = 2018 THEN TotalQty ELSE 0 END) AS INT), ', ',

CAST(SUM(CASE WHEN `Year` = 2019 THEN TotalQty ELSE 0 END) AS INT), ', ',

CAST(SUM(CASE WHEN `Year` = 2020 THEN TotalQty ELSE 0 END) AS INT), ', ',

CAST(SUM(CASE WHEN `Year` = 2021 THEN TotalQty ELSE 0 END) AS INT), ', ',

CAST(SUM(CASE WHEN `Year` = 2022 THEN TotalQty ELSE 0 END) AS INT), ', ',

CAST(SUM(CASE WHEN `Year` = 2023 THEN TotalQty ELSE 0 END) AS INT), ', ',

CAST(SUM(CASE WHEN `Year` = 2024 THEN TotalQty ELSE 0 END) AS INT), ', ',

CAST(SUM(CASE WHEN `Year` = 2025 THEN TotalQty ELSE 0 END) AS INT), ', ',

CAST(SUM(CASE WHEN `Year` = 2026 THEN TotalQty ELSE 0 END) AS INT), ']'

) AS YearlyUsage_YTD,

  

CONCAT('[',

CAST(SUM(CASE WHEN `Year` = 2014 THEN MovementCount ELSE 0 END) AS STRING), ', ',

CAST(SUM(CASE WHEN `Year` = 2015 THEN MovementCount ELSE 0 END) AS STRING), ', ',

CAST(SUM(CASE WHEN `Year` = 2016 THEN MovementCount ELSE 0 END) AS STRING), ', ',

CAST(SUM(CASE WHEN `Year` = 2017 THEN MovementCount ELSE 0 END) AS STRING), ', ',

CAST(SUM(CASE WHEN `Year` = 2018 THEN MovementCount ELSE 0 END) AS STRING), ', ',

CAST(SUM(CASE WHEN `Year` = 2019 THEN MovementCount ELSE 0 END) AS STRING), ', ',

CAST(SUM(CASE WHEN `Year` = 2020 THEN MovementCount ELSE 0 END) AS STRING), ', ',

CAST(SUM(CASE WHEN `Year` = 2021 THEN MovementCount ELSE 0 END) AS STRING), ', ',

CAST(SUM(CASE WHEN `Year` = 2022 THEN MovementCount ELSE 0 END) AS STRING), ', ',

CAST(SUM(CASE WHEN `Year` = 2023 THEN MovementCount ELSE 0 END) AS STRING), ', ',

CAST(SUM(CASE WHEN `Year` = 2024 THEN MovementCount ELSE 0 END) AS STRING), ', ',

CAST(SUM(CASE WHEN `Year` = 2025 THEN MovementCount ELSE 0 END) AS STRING), ', ',

CAST(SUM(CASE WHEN `Year` = 2026 THEN MovementCount ELSE 0 END) AS STRING), ']'

) AS TotalMovementCount_YTD,

  

CAST(SUM(CASE WHEN `Year` BETWEEN 2014 AND 2025 THEN TotalQty ELSE 0 END) AS DECIMAL(18,2))

/ NULLIF(2025 - CASE WHEN mspec.CreateYear > 2014

THEN mspec.CreateYear ELSE 2014 END + 1, 0) AS Avg_Demand,

  

SUM(CASE WHEN `Year` = 2014 THEN MovementCount ELSE 0 END) AS Movement_2014,

SUM(CASE WHEN `Year` = 2015 THEN MovementCount ELSE 0 END) AS Movement_2015,

SUM(CASE WHEN `Year` = 2016 THEN MovementCount ELSE 0 END) AS Movement_2016,

SUM(CASE WHEN `Year` = 2017 THEN MovementCount ELSE 0 END) AS Movement_2017,

SUM(CASE WHEN `Year` = 2018 THEN MovementCount ELSE 0 END) AS Movement_2018,

SUM(CASE WHEN `Year` = 2019 THEN MovementCount ELSE 0 END) AS Movement_2019,

SUM(CASE WHEN `Year` = 2020 THEN MovementCount ELSE 0 END) AS Movement_2020,

SUM(CASE WHEN `Year` = 2021 THEN MovementCount ELSE 0 END) AS Movement_2021,

SUM(CASE WHEN `Year` = 2022 THEN MovementCount ELSE 0 END) AS Movement_2022,

SUM(CASE WHEN `Year` = 2023 THEN MovementCount ELSE 0 END) AS Movement_2023,

SUM(CASE WHEN `Year` = 2024 THEN MovementCount ELSE 0 END) AS Movement_2024,

SUM(CASE WHEN `Year` = 2025 THEN MovementCount ELSE 0 END) AS Movement_2025,

SUM(CASE WHEN `Year` = 2026 THEN MovementCount ELSE 0 END) AS Movement_2026,

  

CAST(SUM(CASE WHEN `Year` = 2014 THEN TotalQty ELSE 0 END) AS INT) AS Usage_2014,

CAST(SUM(CASE WHEN `Year` = 2015 THEN TotalQty ELSE 0 END) AS INT) AS Usage_2015,

CAST(SUM(CASE WHEN `Year` = 2016 THEN TotalQty ELSE 0 END) AS INT) AS Usage_2016,

CAST(SUM(CASE WHEN `Year` = 2017 THEN TotalQty ELSE 0 END) AS INT) AS Usage_2017,

CAST(SUM(CASE WHEN `Year` = 2018 THEN TotalQty ELSE 0 END) AS INT) AS Usage_2018,

CAST(SUM(CASE WHEN `Year` = 2019 THEN TotalQty ELSE 0 END) AS INT) AS Usage_2019,

CAST(SUM(CASE WHEN `Year` = 2020 THEN TotalQty ELSE 0 END) AS INT) AS Usage_2020,

CAST(SUM(CASE WHEN `Year` = 2021 THEN TotalQty ELSE 0 END) AS INT) AS Usage_2021,

CAST(SUM(CASE WHEN `Year` = 2022 THEN TotalQty ELSE 0 END) AS INT) AS Usage_2022,

CAST(SUM(CASE WHEN `Year` = 2023 THEN TotalQty ELSE 0 END) AS INT) AS Usage_2023,

CAST(SUM(CASE WHEN `Year` = 2024 THEN TotalQty ELSE 0 END) AS INT) AS Usage_2024,

CAST(SUM(CASE WHEN `Year` = 2025 THEN TotalQty ELSE 0 END) AS INT) AS Usage_2025,

CAST(SUM(CASE WHEN `Year` = 2026 THEN TotalQty ELSE 0 END) AS INT) AS Usage_2026,

  

CASE WHEN mspec.CreateYear >= 2019 THEN 'F'

WHEN (SUM(CASE WHEN `Year` = 2020 THEN MovementCount ELSE 0 END) > 0

AND SUM(CASE WHEN `Year` = 2019 THEN MovementCount ELSE 0 END) > 0

AND SUM(CASE WHEN `Year` = 2018 THEN MovementCount ELSE 0 END) > 0) THEN 'F'

WHEN (SUM(CASE WHEN `Year` BETWEEN 2014 AND 2020 THEN MovementCount ELSE 0 END) = 0) THEN 'N'

ELSE 'S' END AS Y2020,

  

CASE WHEN mspec.CreateYear >= 2020 THEN 'F'

WHEN (SUM(CASE WHEN `Year` = 2021 THEN MovementCount ELSE 0 END) > 0

AND SUM(CASE WHEN `Year` = 2020 THEN MovementCount ELSE 0 END) > 0

AND SUM(CASE WHEN `Year` = 2019 THEN MovementCount ELSE 0 END) > 0) THEN 'F'

WHEN (SUM(CASE WHEN `Year` BETWEEN 2015 AND 2021 THEN MovementCount ELSE 0 END) = 0) THEN 'N'

ELSE 'S' END AS Y2021,

  

CASE WHEN mspec.CreateYear >= 2021 THEN 'F'

WHEN (SUM(CASE WHEN `Year` = 2022 THEN MovementCount ELSE 0 END) > 0

AND SUM(CASE WHEN `Year` = 2021 THEN MovementCount ELSE 0 END) > 0

AND SUM(CASE WHEN `Year` = 2020 THEN MovementCount ELSE 0 END) > 0) THEN 'F'

WHEN (SUM(CASE WHEN `Year` BETWEEN 2016 AND 2022 THEN MovementCount ELSE 0 END) = 0) THEN 'N'

ELSE 'S' END AS Y2022,

  

CASE WHEN mspec.CreateYear >= 2022 THEN 'F'

WHEN (SUM(CASE WHEN `Year` = 2023 THEN MovementCount ELSE 0 END) > 0

AND SUM(CASE WHEN `Year` = 2022 THEN MovementCount ELSE 0 END) > 0

AND SUM(CASE WHEN `Year` = 2021 THEN MovementCount ELSE 0 END) > 0) THEN 'F'

WHEN (SUM(CASE WHEN `Year` BETWEEN 2017 AND 2023 THEN MovementCount ELSE 0 END) = 0) THEN 'N'

ELSE 'S' END AS Y2023,

  

CASE WHEN mspec.CreateYear >= 2023 THEN 'F'

WHEN (SUM(CASE WHEN `Year` = 2024 THEN MovementCount ELSE 0 END) > 0

AND SUM(CASE WHEN `Year` = 2023 THEN MovementCount ELSE 0 END) > 0

AND SUM(CASE WHEN `Year` = 2022 THEN MovementCount ELSE 0 END) > 0) THEN 'F'

WHEN (SUM(CASE WHEN `Year` BETWEEN 2018 AND 2024 THEN MovementCount ELSE 0 END) = 0) THEN 'N'

ELSE 'S' END AS Y2024,

  

CASE WHEN mspec.CreateYear >= 2024 THEN 'F'

WHEN (SUM(CASE WHEN `Year` = 2025 THEN MovementCount ELSE 0 END) > 0

AND SUM(CASE WHEN `Year` = 2024 THEN MovementCount ELSE 0 END) > 0

AND SUM(CASE WHEN `Year` = 2023 THEN MovementCount ELSE 0 END) > 0) THEN 'F'

WHEN (SUM(CASE WHEN `Year` BETWEEN 2019 AND 2025 THEN MovementCount ELSE 0 END) = 0) THEN 'N'

ELSE 'S' END AS Y2025,

  

CASE WHEN mspec.CreateYear >= 2025 THEN 'F'

WHEN (SUM(CASE WHEN `Year` = 2026 THEN MovementCount ELSE 0 END) > 0

AND SUM(CASE WHEN `Year` = 2025 THEN MovementCount ELSE 0 END) > 0

AND SUM(CASE WHEN `Year` = 2024 THEN MovementCount ELSE 0 END) > 0) THEN 'F'

WHEN (SUM(CASE WHEN `Year` BETWEEN 2020 AND 2026 THEN MovementCount ELSE 0 END) = 0) THEN 'N'

ELSE 'S' END AS Y2026

  

FROM Mat_spec mspec

LEFT JOIN YearlyUsage y ON mspec.MatNo = y.MatNo

GROUP BY mspec.MatNo, mspec.MatDesc, mspec.CreateYear

)

  

SELECT

ms.MatNo,

ms.MatDesc,

mspec.Plant,

mspec.ExtMatGrp,

mspec.MovingPrice,

mspec.IsInsurance,

ms.CreateYear,

CAST(ms.CreateYear AS STRING) AS CreateYear_text,

CASE mspec.BU_Rank

WHEN 1 THEN 'MRR' WHEN 2 THEN 'Vinyl' WHEN 3 THEN 'Polymer'

WHEN 4 THEN 'ROC' WHEN 5 THEN 'MOC' ELSE 'MMA'

END AS BU,

u.description AS unspsc_description,

ms.YearlyUsage_YTD,

ms.TotalMovementCount_YTD,

ms.Avg_Demand,

  

ms.Usage_2014, ms.Usage_2015, ms.Usage_2016, ms.Usage_2017, ms.Usage_2018,

ms.Usage_2019, ms.Usage_2020, ms.Usage_2021, ms.Usage_2022, ms.Usage_2023,

ms.Usage_2024, ms.Usage_2025, ms.Usage_2026,

  

ms.Movement_2014, ms.Movement_2015, ms.Movement_2016, ms.Movement_2017, ms.Movement_2018,

ms.Movement_2019, ms.Movement_2020, ms.Movement_2021, ms.Movement_2022, ms.Movement_2023,

ms.Movement_2024, ms.Movement_2025, ms.Movement_2026,

  

ms.Y2020, ms.Y2021, ms.Y2022, ms.Y2023, ms.Y2024, ms.Y2025, ms.Y2026,

  

COALESCE(l.AverageLeadTime_Days, 0) AS AverageLeadTime_Days,

COALESCE(l.LeadTimes_Days, '0') AS LeadTimes_Days,

COALESCE(l.LatestVendor, '0') AS LatestVendor,

COALESCE(l.PONumber_Concated, '0') AS PONumber_Concated

  

FROM Movement_sum ms

LEFT JOIN LeadTime l ON ms.MatNo = l.MatNo

LEFT JOIN Mat_spec mspec ON ms.MatNo = mspec.MatNo

LEFT JOIN chemext_fabrics_rmtlakesql.dbo.master_unspsc u

ON TRIM(CAST(u.unspsc_code AS STRING)) = TRIM(CAST(mspec.ExtMatGrp AS STRING))

WHERE mspec.BU_Rank = 4


WITH

  
  

-- ─────────────────────────────────────────────────────────────

-- SOURCE 1 : Daily ODM (EBA 1st Priority)

-- ─────────────────────────────────────────────────────────────

src_daily_odm AS (

SELECT

CAST(EBA_DATE AS DATE) AS eba_date,

DATA_ELEMENT_CODE AS code,

NUMBER_VALUE AS raw_value

FROM chemlake_uc.chemlake_rt_curated_eba.universal_table_view_current_latest

WHERE PROCESS_NAME = 'ROC-MOC Daily Feed and Product Monitoring'

AND SHEET_NAME IN (

'INPUT_NAPHTHA', 'INPUT_FURNACE_PL', 'INPUT_ARU_BTU',

'INPUT_HYDROGEN', 'INPUT_C2_DAILY', 'INPUT_C3_DAILY',

'INPUT_C4_OCU', 'INPUT CKB DAILY'

)

AND EBA_DATE_TYPE = 'Daily'

AND EBA_DATE >= '2026-09-01'

AND DATA_ELEMENT_CODE IN (

'ODMNPL002','ODMNPL004','ODMNPL027','ODMNPL028','ODMNPL029',

'ODMNPL030','ODMNPL031','ODMNPL032','ODMNPL142',

'ODMFPL027','ODMFPL028','ODMFPL029','ODMFPL030','ODMFPL031',

'ODMFPL032','ODMFPL034','ODMFPL035','ODMFPL045','ODMFPL046',

'ODMFPL047','ODMFPL076','ODMFPL099',

'ODMPPL019','ODMPPL020','ODMPPL026','ODMPPL027','ODMPPL028',

'ODMPPL054','ODMPPL056','ODMPPL065','ODMPPL066',

'ODMH2P006','ODMH2P007','ODMH2P008','ODMH2P009','ODMH2P010',

'ODMH2P011','ODMH2P012',

'ODMC2P001','ODMC3P001','ODMC4P015','ODMCKB001','ODMCKB002'

)

),

  
  

-- ─────────────────────────────────────────────────────────────

-- SOURCE 2 : Daily OPM (EBA 2nd Priority)

-- ─────────────────────────────────────────────────────────────

src_daily_opm_cur AS (

SELECT

CAST(EBA_DATE AS DATE) AS eba_date,

DATA_ELEMENT_CODE AS code,

NUMBER_VALUE AS raw_value

FROM chemlake_uc.chemlake_rt_curated_eba.universal_table_view_current_latest

WHERE PROCESS_NAME = 'Olefins Performance Monitoring'

AND SHEET_NAME = 'INPUT_OMB_ROC_DAILY'

AND SCENARIO = 'EA'

AND EBA_DATE_TYPE = 'Daily'

AND EBA_DATE >= '2026-09-01'

AND DATA_ELEMENT_CODE IN (

'OPMRDB001','OPMRDB002','OPMRDB003','OPMRDB004','OPMRDB005',

'OPMRDB006','OPMRDB007','OPMRDB008','OPMRDB009','OPMRDB010',

'OPMRDB011','OPMRDB012','OPMRDB013','OPMRDB014','OPMRDB015',

'OPMRDB016','OPMRDB018','OPMRDB019','OPMRDB021',

'OPMRDB022','OPMRDB023','OPMRDB024','OPMRDB025',

'OPMRDB030','OPMRDB031','OPMRDB032','OPMRDB033',

'OPMRDB035','OPMRDB036','OPMRDB037','OPMRDB038',

'OPMRDB039','OPMRDB040','OPMRDB041','OPMRDB042',

'OPMRDB045','OPMRDB079','OPMRDB089','OPMRDB090',

'OPMRDB091','OPMRDB092','OPMRDB093','OPMRDB094',

'ODMOPM001','ODMOPM002','ODMOPM003'

)

QUALIFY SCENARIO_DATE = MAX(SCENARIO_DATE) OVER (

PARTITION BY EBA_DATE, DATA_ELEMENT_CODE)

),

  
  

src_daily_opm_stg AS (

SELECT

CAST(EBA_DATE AS DATE) AS eba_date,

DATA_ELEMENT_CODE AS code,

NUMBER_VALUE AS raw_value

FROM chemlake_uc.chemlake_usr_stage_eba.vchembi_trn_eba_latest

WHERE PROCESS_NAME = 'Olefins Performance Monitoring'

AND SHEET_NAME = 'INPUT_OMB_ROC_DAILY'

AND SCENARIO = 'EA'

AND EBA_DATE >= '2026-09-01'

AND DATA_ELEMENT_CODE IN (

'ODMOPM001','ODMOPM002','ODMOPM003',

'OPMRDB089','OPMRDB090','OPMRDB091',

'OPMRDB092','OPMRDB093','OPMRDB094'

)

QUALIFY SCENARIO_DATE = MAX(SCENARIO_DATE) OVER (

PARTITION BY EBA_DATE, DATA_ELEMENT_CODE)

),

  
  

src_daily_opm AS (

SELECT eba_date, code, raw_value FROM src_daily_opm_cur

UNION ALL

SELECT s.eba_date, s.code, s.raw_value

FROM src_daily_opm_stg s

WHERE NOT EXISTS (

SELECT 1 FROM src_daily_opm_cur c

WHERE c.eba_date = s.eba_date AND c.code = s.code)

),

  
  

-- ─────────────────────────────────────────────────────────────

-- SOURCE 3 : Monthly H05ROC (EBA 3rd Priority)

-- ─────────────────────────────────────────────────────────────

src_monthly_h05_cur AS (

SELECT

CAST(EBA_DATE AS DATE) AS eba_date,

DATA_ELEMENT_CODE AS code,

NUMBER_VALUE AS raw_value

FROM chemlake_uc.chemlake_rt_curated_eba.universal_table_view_current_latest

WHERE PROCESS_NAME = 'H05 Olefins Monthly Business Optimization'

AND SHEET_NAME = 'INPUT H05 ROC'

AND SCENARIO = 'EA'

AND EBA_DATE_TYPE = 'Monthly'

AND EBA_DATE >= '2026-09-01'

AND DATA_ELEMENT_CODE IN (

'H05ROC001','H05ROC003','H05ROC005','H05ROC007','H05ROC008',

'H05ROC009','H05ROC010','H05ROC013','H05ROC014','H05ROC015',

'H05ROC016','H05ROC017','H05ROC018','H05ROC020','H05ROC021',

'H05ROC022','H05ROC023','H05ROC024','H05ROC025','H05ROC026',

'H05ROC027','H05ROC028','H05ROC029','H05ROC031','H05ROC032',

'H05ROC033','H05ROC034','H05ROC035','H05ROC036','H05ROC037',

'H05ROC038','H05ROC041','H05ROC042','H05ROC043','H05ROC045',

'H05ROC046','H05ROC048','H05ROC049','H05ROC056','H05ROC076',

'H05ROC238','H05ROC270','H05ROC275','H05ROC279','H05ROC284',

'H05ROC285','H05ROC294','H05ROC296','H05ROC297','H05ROC306',

'H05ROC309','H05ROC310','H05ROC313','H05ROC314','H05ROC326',

'H05ROC330','H05ROC419'

)

QUALIFY SCENARIO_DATE = MAX(SCENARIO_DATE) OVER (

PARTITION BY EBA_DATE, DATA_ELEMENT_CODE)

),

  
  

src_monthly_h05_stg AS (

SELECT

CAST(EBA_DATE AS DATE) AS eba_date,

DATA_ELEMENT_CODE AS code,

NUMBER_VALUE AS raw_value

FROM chemlake_uc.chemlake_usr_stage_eba.vchembi_trn_eba_latest

WHERE PROCESS_NAME = 'H05 Olefins Monthly Business Optimization'

AND SHEET_NAME = 'INPUT H05 ROC'

AND SCENARIO = 'EA'

AND UPPER(DATA_ELEMENT_CODE) IN ('H05ROC301','H05ROC305','H05ROC330')

QUALIFY SCENARIO_DATE = MAX(SCENARIO_DATE) OVER (

PARTITION BY EBA_DATE, DATA_ELEMENT_CODE)

),

  
  

src_monthly_h05 AS (

SELECT eba_date, code, raw_value FROM src_monthly_h05_cur

UNION ALL

SELECT s.eba_date, s.code, s.raw_value

FROM src_monthly_h05_stg s

WHERE NOT EXISTS (

SELECT 1 FROM src_monthly_h05_cur c

WHERE c.eba_date = s.eba_date AND c.code = s.code)

),

  
  

-- ─────────────────────────────────────────────────────────────

-- PIVOT each source into one wide row per date

-- ─────────────────────────────────────────────────────────────

odm AS (

SELECT

eba_date,

MAX(CASE WHEN code = 'ODMNPL002' THEN raw_value END) AS ODMNPL002,

MAX(CASE WHEN code = 'ODMNPL004' THEN raw_value END) AS ODMNPL004,

MAX(CASE WHEN code = 'ODMNPL027' THEN raw_value END) AS ODMNPL027,

MAX(CASE WHEN code = 'ODMNPL028' THEN raw_value END) AS ODMNPL028,

MAX(CASE WHEN code = 'ODMNPL029' THEN raw_value END) AS ODMNPL029,

MAX(CASE WHEN code = 'ODMNPL030' THEN raw_value END) AS ODMNPL030,

MAX(CASE WHEN code = 'ODMNPL031' THEN raw_value END) AS ODMNPL031,

MAX(CASE WHEN code = 'ODMNPL032' THEN raw_value END) AS ODMNPL032,

MAX(CASE WHEN code = 'ODMNPL142' THEN raw_value END) AS ODMNPL142,

MAX(CASE WHEN code = 'ODMFPL027' THEN raw_value END) AS ODMFPL027,

MAX(CASE WHEN code = 'ODMFPL028' THEN raw_value END) AS ODMFPL028,

MAX(CASE WHEN code = 'ODMFPL029' THEN raw_value END) AS ODMFPL029,

MAX(CASE WHEN code = 'ODMFPL030' THEN raw_value END) AS ODMFPL030,

MAX(CASE WHEN code = 'ODMFPL031' THEN raw_value END) AS ODMFPL031,

MAX(CASE WHEN code = 'ODMFPL032' THEN raw_value END) AS ODMFPL032,

MAX(CASE WHEN code = 'ODMFPL034' THEN raw_value END) AS ODMFPL034,

MAX(CASE WHEN code = 'ODMFPL035' THEN raw_value END) AS ODMFPL035,

MAX(CASE WHEN code = 'ODMFPL045' THEN raw_value END) AS ODMFPL045,

MAX(CASE WHEN code = 'ODMFPL046' THEN raw_value END) AS ODMFPL046,

MAX(CASE WHEN code = 'ODMFPL047' THEN raw_value END) AS ODMFPL047,

MAX(CASE WHEN code = 'ODMFPL076' THEN raw_value END) AS ODMFPL076,

MAX(CASE WHEN code = 'ODMFPL099' THEN raw_value END) AS ODMFPL099,

MAX(CASE WHEN code = 'ODMPPL019' THEN raw_value END) AS ODMPPL019,

MAX(CASE WHEN code = 'ODMPPL020' THEN raw_value END) AS ODMPPL020,

MAX(CASE WHEN code = 'ODMPPL026' THEN raw_value END) AS ODMPPL026,

MAX(CASE WHEN code = 'ODMPPL027' THEN raw_value END) AS ODMPPL027,

MAX(CASE WHEN code = 'ODMPPL028' THEN raw_value END) AS ODMPPL028,

MAX(CASE WHEN code = 'ODMPPL054' THEN raw_value END) AS ODMPPL054,

MAX(CASE WHEN code = 'ODMPPL056' THEN raw_value END) AS ODMPPL056,

MAX(CASE WHEN code = 'ODMPPL065' THEN raw_value END) AS ODMPPL065,

MAX(CASE WHEN code = 'ODMPPL066' THEN raw_value END) AS ODMPPL066,

MAX(CASE WHEN code = 'ODMH2P006' THEN raw_value END) AS ODMH2P006,

MAX(CASE WHEN code = 'ODMH2P007' THEN raw_value END) AS ODMH2P007,

MAX(CASE WHEN code = 'ODMH2P008' THEN raw_value END) AS ODMH2P008,

MAX(CASE WHEN code = 'ODMH2P009' THEN raw_value END) AS ODMH2P009,

MAX(CASE WHEN code = 'ODMH2P010' THEN raw_value END) AS ODMH2P010,

MAX(CASE WHEN code = 'ODMH2P011' THEN raw_value END) AS ODMH2P011,

MAX(CASE WHEN code = 'ODMH2P012' THEN raw_value END) AS ODMH2P012,

MAX(CASE WHEN code = 'ODMC2P001' THEN raw_value END) AS ODMC2P001,

MAX(CASE WHEN code = 'ODMC3P001' THEN raw_value END) AS ODMC3P001,

MAX(CASE WHEN code = 'ODMC4P015' THEN raw_value END) AS ODMC4P015,

MAX(CASE WHEN code = 'ODMCKB001' THEN raw_value END) AS ODMCKB001,

MAX(CASE WHEN code = 'ODMCKB002' THEN raw_value END) AS ODMCKB002

FROM src_daily_odm GROUP BY eba_date

),

  
  

opm AS (

SELECT

eba_date,

MAX(CASE WHEN code = 'OPMRDB001' THEN raw_value END) AS OPMRDB001,

MAX(CASE WHEN code = 'OPMRDB002' THEN raw_value END) AS OPMRDB002,

MAX(CASE WHEN code = 'OPMRDB003' THEN raw_value END) AS OPMRDB003,

MAX(CASE WHEN code = 'OPMRDB004' THEN raw_value END) AS OPMRDB004,

MAX(CASE WHEN code = 'OPMRDB005' THEN raw_value END) AS OPMRDB005,

MAX(CASE WHEN code = 'OPMRDB006' THEN raw_value END) AS OPMRDB006,

MAX(CASE WHEN code = 'OPMRDB007' THEN raw_value END) AS OPMRDB007,

MAX(CASE WHEN code = 'OPMRDB008' THEN raw_value END) AS OPMRDB008,

MAX(CASE WHEN code = 'OPMRDB009' THEN raw_value END) AS OPMRDB009,

MAX(CASE WHEN code = 'OPMRDB010' THEN raw_value END) AS OPMRDB010,

MAX(CASE WHEN code = 'OPMRDB011' THEN raw_value END) AS OPMRDB011,

MAX(CASE WHEN code = 'OPMRDB012' THEN raw_value END) AS OPMRDB012,

MAX(CASE WHEN code = 'OPMRDB013' THEN raw_value END) AS OPMRDB013,

MAX(CASE WHEN code = 'OPMRDB014' THEN raw_value END) AS OPMRDB014,

MAX(CASE WHEN code = 'OPMRDB015' THEN raw_value END) AS OPMRDB015,

MAX(CASE WHEN code = 'OPMRDB016' THEN raw_value END) AS OPMRDB016,

MAX(CASE WHEN code = 'OPMRDB018' THEN raw_value END) AS OPMRDB018,

MAX(CASE WHEN code = 'OPMRDB019' THEN raw_value END) AS OPMRDB019,

MAX(CASE WHEN code = 'OPMRDB021' THEN raw_value END) AS OPMRDB021,

MAX(CASE WHEN code = 'OPMRDB022' THEN raw_value END) AS OPMRDB022,

MAX(CASE WHEN code = 'OPMRDB023' THEN raw_value END) AS OPMRDB023,

MAX(CASE WHEN code = 'OPMRDB024' THEN raw_value END) AS OPMRDB024,

MAX(CASE WHEN code = 'OPMRDB025' THEN raw_value END) AS OPMRDB025,

MAX(CASE WHEN code = 'OPMRDB030' THEN raw_value END) AS OPMRDB030,

MAX(CASE WHEN code = 'OPMRDB031' THEN raw_value END) AS OPMRDB031,

MAX(CASE WHEN code = 'OPMRDB032' THEN raw_value END) AS OPMRDB032,

MAX(CASE WHEN code = 'OPMRDB033' THEN raw_value END) AS OPMRDB033,

MAX(CASE WHEN code = 'OPMRDB035' THEN raw_value END) AS OPMRDB035,

MAX(CASE WHEN code = 'OPMRDB036' THEN raw_value END) AS OPMRDB036,

MAX(CASE WHEN code = 'OPMRDB037' THEN raw_value END) AS OPMRDB037,

MAX(CASE WHEN code = 'OPMRDB038' THEN raw_value END) AS OPMRDB038,

MAX(CASE WHEN code = 'OPMRDB039' THEN raw_value END) AS OPMRDB039,

MAX(CASE WHEN code = 'OPMRDB040' THEN raw_value END) AS OPMRDB040,

MAX(CASE WHEN code = 'OPMRDB041' THEN raw_value END) AS OPMRDB041,

MAX(CASE WHEN code = 'OPMRDB042' THEN raw_value END) AS OPMRDB042,

MAX(CASE WHEN code = 'OPMRDB045' THEN raw_value END) AS OPMRDB045,

MAX(CASE WHEN code = 'OPMRDB079' THEN raw_value END) AS OPMRDB079,

MAX(CASE WHEN code = 'OPMRDB089' THEN raw_value END) AS OPMRDB089,

MAX(CASE WHEN code = 'OPMRDB090' THEN raw_value END) AS OPMRDB090,

MAX(CASE WHEN code = 'OPMRDB091' THEN raw_value END) AS OPMRDB091,

MAX(CASE WHEN code = 'OPMRDB092' THEN raw_value END) AS OPMRDB092,

MAX(CASE WHEN code = 'OPMRDB093' THEN raw_value END) AS OPMRDB093,

MAX(CASE WHEN code = 'OPMRDB094' THEN raw_value END) AS OPMRDB094,

MAX(CASE WHEN code = 'ODMOPM001' THEN raw_value END) AS ODMOPM001,

MAX(CASE WHEN code = 'ODMOPM002' THEN raw_value END) AS ODMOPM002,

MAX(CASE WHEN code = 'ODMOPM003' THEN raw_value END) AS ODMOPM003

FROM src_daily_opm GROUP BY eba_date

),

  
  

h05 AS (

SELECT

eba_date,

DAY(LAST_DAY(eba_date)) AS days_in_month,

MAX(CASE WHEN code = 'H05ROC001' THEN raw_value END) AS H05ROC001,

MAX(CASE WHEN code = 'H05ROC003' THEN raw_value END) AS H05ROC003,

MAX(CASE WHEN code = 'H05ROC005' THEN raw_value END) AS H05ROC005,

MAX(CASE WHEN code = 'H05ROC007' THEN raw_value END) AS H05ROC007,

MAX(CASE WHEN code = 'H05ROC008' THEN raw_value END) AS H05ROC008,

MAX(CASE WHEN code = 'H05ROC009' THEN raw_value END) AS H05ROC009,

MAX(CASE WHEN code = 'H05ROC010' THEN raw_value END) AS H05ROC010,

MAX(CASE WHEN code = 'H05ROC013' THEN raw_value END) AS H05ROC013,

MAX(CASE WHEN code = 'H05ROC014' THEN raw_value END) AS H05ROC014,

MAX(CASE WHEN code = 'H05ROC015' THEN raw_value END) AS H05ROC015,

MAX(CASE WHEN code = 'H05ROC016' THEN raw_value END) AS H05ROC016,

MAX(CASE WHEN code = 'H05ROC017' THEN raw_value END) AS H05ROC017,

MAX(CASE WHEN code = 'H05ROC018' THEN raw_value END) AS H05ROC018,

MAX(CASE WHEN code = 'H05ROC020' THEN raw_value END) AS H05ROC020,

MAX(CASE WHEN code = 'H05ROC021' THEN raw_value END) AS H05ROC021,

MAX(CASE WHEN code = 'H05ROC022' THEN raw_value END) AS H05ROC022,

MAX(CASE WHEN code = 'H05ROC023' THEN raw_value END) AS H05ROC023,

MAX(CASE WHEN code = 'H05ROC024' THEN raw_value END) AS H05ROC024,

MAX(CASE WHEN code = 'H05ROC025' THEN raw_value END) AS H05ROC025,

MAX(CASE WHEN code = 'H05ROC026' THEN raw_value END) AS H05ROC026,

MAX(CASE WHEN code = 'H05ROC027' THEN raw_value END) AS H05ROC027,

MAX(CASE WHEN code = 'H05ROC028' THEN raw_value END) AS H05ROC028,

MAX(CASE WHEN code = 'H05ROC029' THEN raw_value END) AS H05ROC029,

MAX(CASE WHEN code = 'H05ROC031' THEN raw_value END) AS H05ROC031,

MAX(CASE WHEN code = 'H05ROC032' THEN raw_value END) AS H05ROC032,

MAX(CASE WHEN code = 'H05ROC033' THEN raw_value END) AS H05ROC033,

MAX(CASE WHEN code = 'H05ROC034' THEN raw_value END) AS H05ROC034,

MAX(CASE WHEN code = 'H05ROC035' THEN raw_value END) AS H05ROC035,

MAX(CASE WHEN code = 'H05ROC036' THEN raw_value END) AS H05ROC036,

MAX(CASE WHEN code = 'H05ROC037' THEN raw_value END) AS H05ROC037,

MAX(CASE WHEN code = 'H05ROC038' THEN raw_value END) AS H05ROC038,

MAX(CASE WHEN code = 'H05ROC041' THEN raw_value END) AS H05ROC041,

MAX(CASE WHEN code = 'H05ROC042' THEN raw_value END) AS H05ROC042,

MAX(CASE WHEN code = 'H05ROC043' THEN raw_value END) AS H05ROC043,

MAX(CASE WHEN code = 'H05ROC045' THEN raw_value END) AS H05ROC045,

MAX(CASE WHEN code = 'H05ROC046' THEN raw_value END) AS H05ROC046,

MAX(CASE WHEN code = 'H05ROC048' THEN raw_value END) AS H05ROC048,

MAX(CASE WHEN code = 'H05ROC049' THEN raw_value END) AS H05ROC049,

MAX(CASE WHEN code = 'H05ROC056' THEN raw_value END) AS H05ROC056,

MAX(CASE WHEN code = 'H05ROC076' THEN raw_value END) AS H05ROC076,

MAX(CASE WHEN code = 'H05ROC238' THEN raw_value END) AS H05ROC238,

MAX(CASE WHEN code = 'H05ROC270' THEN raw_value END) AS H05ROC270,

MAX(CASE WHEN code = 'H05ROC275' THEN raw_value END) AS H05ROC275,

MAX(CASE WHEN code = 'H05ROC279' THEN raw_value END) AS H05ROC279,

MAX(CASE WHEN code = 'H05ROC284' THEN raw_value END) AS H05ROC284,

MAX(CASE WHEN code = 'H05ROC285' THEN raw_value END) AS H05ROC285,

MAX(CASE WHEN code = 'H05ROC294' THEN raw_value END) AS H05ROC294,

MAX(CASE WHEN code = 'H05ROC296' THEN raw_value END) AS H05ROC296,

MAX(CASE WHEN code = 'H05ROC297' THEN raw_value END) AS H05ROC297,

MAX(CASE WHEN code = 'H05ROC301' THEN raw_value END) AS H05ROC301,

MAX(CASE WHEN code = 'H05ROC305' THEN raw_value END) AS H05ROC305,

MAX(CASE WHEN code = 'H05ROC306' THEN raw_value END) AS H05ROC306,

MAX(CASE WHEN code = 'H05ROC309' THEN raw_value END) AS H05ROC309,

MAX(CASE WHEN code = 'H05ROC310' THEN raw_value END) AS H05ROC310,

MAX(CASE WHEN code = 'H05ROC313' THEN raw_value END) AS H05ROC313,

MAX(CASE WHEN code = 'H05ROC314' THEN raw_value END) AS H05ROC314,

MAX(CASE WHEN code = 'H05ROC326' THEN raw_value END) AS H05ROC326,

MAX(CASE WHEN code = 'H05ROC330' THEN raw_value END) AS H05ROC330,

MAX(CASE WHEN code = 'H05ROC419' THEN raw_value END) AS H05ROC419

FROM src_monthly_h05 GROUP BY eba_date

),

  
  

-- ─────────────────────────────────────────────────────────────

-- PRE-COMPUTE _1st / _2nd / _3rd per KPI

-- ─────────────────────────────────────────────────────────────

kpi_per_priority AS (

SELECT

d.eba_date,

  

-- ── NGL ──────────────────────────────────────────────────

-- v9: ODMNPL027 used as-is (no /24) — matches Excel exactly

COALESCE(odm.ODMNPL027, 0) AS ngl_1st,

COALESCE(opm.OPMRDB002, 0) AS ngl_2nd,

COALESCE(h05.H05ROC021, 0) / 24.0 / h05.days_in_month AS ngl_3rd,

  

-- ── Pentane ──────────────────────────────────────────────

(COALESCE(odm.ODMNPL028, 0) + COALESCE(odm.ODMNPL029, 0)) / 24.0 AS pentane_1st,

COALESCE(opm.OPMRDB003, 0) + COALESCE(opm.OPMRDB004, 0) AS pentane_2nd,

(COALESCE(h05.H05ROC022, 0) + COALESCE(h05.H05ROC270, 0))

/ 24.0 / h05.days_in_month AS pentane_3rd,

  

-- ── Others Liquid ─────────────────────────────────────────

(COALESCE(odm.ODMNPL030, 0) + COALESCE(odm.ODMNPL031, 0)

+ COALESCE(odm.ODMNPL032, 0) + COALESCE(odm.ODMNPL142, 0))

/ 24.0 + 0.2 + 0.4 AS othliq_1st,

COALESCE(opm.OPMRDB005, 0) + COALESCE(opm.OPMRDB006, 0)

+ COALESCE(opm.OPMRDB007, 0) + 0.2

+ COALESCE(opm.OPMRDB021, 0) + COALESCE(opm.OPMRDB018, 0)

+ COALESCE(opm.OPMRDB093, 0) AS othliq_2nd,

(COALESCE(h05.H05ROC037, 0) + COALESCE(h05.H05ROC038, 0)

+ COALESCE(h05.H05ROC296, 0) + COALESCE(h05.H05ROC041, 0)

+ COALESCE(h05.H05ROC305, 0) + COALESCE(h05.H05ROC042, 0)

+ COALESCE(h05.H05ROC043, 0) + COALESCE(h05.H05ROC056, 0)

+ COALESCE(h05.H05ROC314, 0) + COALESCE(h05.H05ROC306, 0)

+ COALESCE(h05.H05ROC313, 0)) / 24.0 / h05.days_in_month AS othliq_3rd,

  

-- ── 2Raff1R ───────────────────────────────────────────────

COALESCE(odm.ODMFPL032, 0) AS raff1r_1st,

COALESCE(opm.OPMRDB015, 0) AS raff1r_2nd,

COALESCE(h05.H05ROC032, 0) / 24.0 / h05.days_in_month AS raff1r_3rd,

  

-- ── Raff-II ───────────────────────────────────────────────

COALESCE(odm.ODMFPL031, 0) + COALESCE(odm.ODMFPL046, 0)

+ COALESCE(odm.ODMFPL045, 0) AS raffii_1st,

COALESCE(opm.OPMRDB014, 0) AS raffii_2nd,

(COALESCE(h05.H05ROC031, 0) + COALESCE(h05.H05ROC310, 0))

/ 24.0 / h05.days_in_month AS raffii_3rd,

  

-- ── LPG ───────────────────────────────────────────────────

COALESCE(odm.ODMFPL028, 0) + COALESCE(odm.ODMFPL029, 0)

+ COALESCE(odm.ODMFPL030, 0) AS lpg_1st,

COALESCE(opm.OPMRDB008, 0) + COALESCE(opm.OPMRDB009, 0)

+ COALESCE(opm.OPMRDB010, 0) + COALESCE(opm.OPMRDB011, 0) AS lpg_2nd,

(COALESCE(h05.H05ROC023, 0) + COALESCE(h05.H05ROC024, 0)

+ COALESCE(h05.H05ROC025, 0) + COALESCE(h05.H05ROC026, 0))

/ 24.0 / h05.days_in_month AS lpg_3rd,

  

-- ── Propane ───────────────────────────────────────────────

COALESCE(odm.ODMFPL027, 0) AS propane_1st,

COALESCE(opm.OPMRDB012, 0) + COALESCE(opm.OPMRDB013, 0)

+ COALESCE(opm.OPMRDB019, 0) AS propane_2nd,

(COALESCE(h05.H05ROC301, 0) + COALESCE(h05.H05ROC028, 0)

+ COALESCE(h05.H05ROC027, 0) + COALESCE(h05.H05ROC279, 0)

+ COALESCE(h05.H05ROC309, 0)) / 24.0 / h05.days_in_month AS propane_3rd,

  

-- ── Ethane ────────────────────────────────────────────────

COALESCE(odm.ODMFPL099, 0) AS ethane_1st,

COALESCE(opm.OPMRDB092, 0) AS ethane_2nd,

COALESCE(h05.H05ROC285, 0) / 24.0 / h05.days_in_month AS ethane_3rd,

  

-- ── Others Gas ────────────────────────────────────────────

COALESCE(odm.ODMFPL047, 0) + COALESCE(odm.ODMFPL035, 0)

+ COALESCE(odm.ODMFPL034, 0) AS othgas_1st,

COALESCE(opm.ODMOPM001, 0) + COALESCE(opm.ODMOPM002, 0)

+ COALESCE(opm.ODMOPM003, 0) + COALESCE(opm.OPMRDB016, 0)

+ COALESCE(opm.OPMRDB018, 0) + COALESCE(opm.OPMRDB019, 0) AS othgas_2nd,

(COALESCE(h05.H05ROC297, 0) + COALESCE(h05.H05ROC238, 0)

+ COALESCE(h05.H05ROC029, 0) + COALESCE(h05.H05ROC033, 0)

+ COALESCE(h05.H05ROC034, 0) + COALESCE(h05.H05ROC035, 0)

+ COALESCE(h05.H05ROC036, 0)) / 24.0 / h05.days_in_month AS othgas_3rd,

  

-- ── Pygas External ────────────────────────────────────────

CASE WHEN odm.ODMPPL019 IS NOT NULL

THEN GREATEST(

-( COALESCE(odm.ODMPPL019, 0)

- (COALESCE(odm.ODMPPL020, 0)

- (COALESCE(odm.ODMPPL054, 0)

+ COALESCE(odm.ODMPPL056, 0)) / 24.0)), 0)

END AS pygasext_1st,

CASE WHEN opm.OPMRDB091 IS NOT NULL

THEN GREATEST(

-( COALESCE(opm.OPMRDB091, 0)

- (COALESCE(opm.OPMRDB089, 0)

- COALESCE(opm.OPMRDB035, 0) - COALESCE(opm.OPMRDB036, 0)

- COALESCE(opm.OPMRDB037, 0) - COALESCE(opm.OPMRDB038, 0)))

+ COALESCE(opm.OPMRDB035, 0) + COALESCE(opm.OPMRDB036, 0), 0)

END AS pygasext_2nd,

GREATEST(

(COALESCE(h05.H05ROC048, 0) + COALESCE(h05.H05ROC046, 0)

+ COALESCE(h05.H05ROC045, 0)

+ CASE WHEN COALESCE(h05.H05ROC007, 0) < 0

THEN -h05.H05ROC007 ELSE 0 END)

/ 24.0 / h05.days_in_month, 0) AS pygasext_3rd,

  

-- ── Naphtha 2nd and 3rd (direct) ──────────────────────────

COALESCE(opm.OPMRDB001, 0) AS naphtha_2nd,

COALESCE(h05.H05ROC020, 0) / 24.0 / h05.days_in_month AS naphtha_3rd,

  

-- ── ODM Production components (for Naphtha 1st derivation) ──

(COALESCE(odm.ODMH2P006, 0) + COALESCE(odm.ODMH2P007, 0)

+ COALESCE(odm.ODMH2P008, 0) + COALESCE(odm.ODMH2P009, 0)

+ COALESCE(odm.ODMH2P010, 0) + COALESCE(odm.ODMH2P011, 0)

+ COALESCE(odm.ODMH2P012, 0)) / 11125.0 AS h2_odm_tph,

COALESCE(odm.ODMC2P001, 0) * 0.52 AS fuelgas_odm,

COALESCE(odm.ODMC2P001, 0) AS c2_odm,

COALESCE(odm.ODMC3P001, 0) AS c3_odm,

COALESCE(odm.ODMC4P015, 0) AS c4_odm,

CASE WHEN odm.ODMPPL019 IS NOT NULL

THEN GREATEST(

COALESCE(odm.ODMPPL019, 0)

- (COALESCE(odm.ODMPPL020, 0)

- (COALESCE(odm.ODMPPL054, 0)

+ COALESCE(odm.ODMPPL056, 0)) / 24.0), 0)

ELSE 0

END AS pygasnet_odm,

COALESCE(odm.ODMCKB001, 0) AS ckbprod_odm,

COALESCE(odm.ODMPPL026, 0) AS benz_odm,

COALESCE(odm.ODMPPL027, 0) AS tol_odm,

COALESCE(odm.ODMPPL028, 0) AS c8_odm,

COALESCE(odm.ODMPPL065, 0) AS cmix_odm,

COALESCE(odm.ODMPPL066, 0) AS na40_odm,

COALESCE(odm.ODMFPL076, 0) AS othprod_odm,

-- ODM Gas feed

COALESCE(odm.ODMFPL032, 0) AS raff1r_odm,

COALESCE(odm.ODMFPL031, 0) + COALESCE(odm.ODMFPL046, 0)

+ COALESCE(odm.ODMFPL045, 0) AS raffii_odm,

COALESCE(odm.ODMFPL028, 0) + COALESCE(odm.ODMFPL029, 0)

+ COALESCE(odm.ODMFPL030, 0) AS lpg_odm,

COALESCE(odm.ODMFPL027, 0) AS propane_odm,

COALESCE(odm.ODMFPL099, 0) AS ethane_odm,

COALESCE(odm.ODMFPL047, 0) + COALESCE(odm.ODMFPL035, 0)

+ COALESCE(odm.ODMFPL034, 0) AS othgas_odm,

-- ODM Intermediate feed

CASE WHEN odm.ODMPPL019 IS NOT NULL

THEN GREATEST(

-( COALESCE(odm.ODMPPL019, 0)

- (COALESCE(odm.ODMPPL020, 0)

- (COALESCE(odm.ODMPPL054, 0)

+ COALESCE(odm.ODMPPL056, 0)) / 24.0)), 0)

ELSE 0

END AS pygasext_odm,

COALESCE(odm.ODMPPL054, 0) / 24.0 AS btret_odm,

COALESCE(odm.ODMPPL056, 0) / 24.0 AS c9_odm,

  

-- ── odm_prod_present: Production_Total_ODM > 0 ───────────

-- Uses only direct product measurement codes (v8 fix: Pygas Net removed)

CASE

WHEN (

(COALESCE(odm.ODMH2P006, 0) + COALESCE(odm.ODMH2P007, 0)

+ COALESCE(odm.ODMH2P008, 0) + COALESCE(odm.ODMH2P009, 0)

+ COALESCE(odm.ODMH2P010, 0) + COALESCE(odm.ODMH2P011, 0)

+ COALESCE(odm.ODMH2P012, 0)) / 11125.0

+ COALESCE(odm.ODMC2P001, 0) * 1.52

+ COALESCE(odm.ODMC3P001, 0)

+ COALESCE(odm.ODMC4P015, 0)

+ COALESCE(odm.ODMCKB001, 0)

+ COALESCE(odm.ODMPPL026, 0)

+ COALESCE(odm.ODMPPL027, 0)

+ COALESCE(odm.ODMPPL028, 0)

+ COALESCE(odm.ODMPPL065, 0)

+ COALESCE(odm.ODMPPL066, 0)

+ COALESCE(odm.ODMFPL076, 0)

) > 0

THEN 1 ELSE 0

END AS odm_prod_present,

  

-- ── BT-Return ─────────────────────────────────────────────

COALESCE(odm.ODMPPL054, 0) / 24.0 AS btret_1st,

COALESCE(opm.OPMRDB037, 0) AS btret_2nd,

COALESCE(h05.H05ROC049, 0) / 24.0 / h05.days_in_month AS btret_3rd,

  

-- ── C9+ ───────────────────────────────────────────────────

COALESCE(odm.ODMPPL056, 0) / 24.0 AS c9_1st,

COALESCE(opm.OPMRDB038, 0) AS c9_2nd,

COALESCE(h05.H05ROC330, 0) / 24.0 / h05.days_in_month AS c9_3rd,

  

-- ── H2 Sale (NM3/H) ───────────────────────────────────────

COALESCE(odm.ODMH2P006, 0) + COALESCE(odm.ODMH2P007, 0)

+ COALESCE(odm.ODMH2P008, 0) + COALESCE(odm.ODMH2P009, 0)

+ COALESCE(odm.ODMH2P010, 0) + COALESCE(odm.ODMH2P011, 0)

+ COALESCE(odm.ODMH2P012, 0) AS h2_1st,

(COALESCE(opm.OPMRDB022, 0) - COALESCE(opm.OPMRDB039, 0)) * 11125.0 AS h2_2nd,

COALESCE(h05.H05ROC016, 0) * 11125.0 / 24.0 / h05.days_in_month AS h2_3rd,

  

-- ── Fuel Gas ──────────────────────────────────────────────

COALESCE(odm.ODMC2P001, 0) * 0.52 AS fuelgas_1st,

COALESCE(opm.OPMRDB023, 0) AS fuelgas_2nd,

COALESCE(h05.H05ROC419, 0) / 24.0 / h05.days_in_month AS fuelgas_3rd,

  

-- ── Ethylene ──────────────────────────────────────────────

COALESCE(odm.ODMC2P001, 0) AS c2_1st,

COALESCE(opm.OPMRDB024, 0) AS c2_2nd,

COALESCE(h05.H05ROC001, 0) / 24.0 / h05.days_in_month AS c2_3rd,

  

-- ── Propylene ─────────────────────────────────────────────

COALESCE(odm.ODMC3P001, 0) AS c3_1st,

COALESCE(opm.OPMRDB025, 0) AS c3_2nd,

COALESCE(h05.H05ROC003, 0) / 24.0 / h05.days_in_month AS c3_3rd,

  

-- ── Mixed C4 ──────────────────────────────────────────────

COALESCE(odm.ODMC4P015, 0) AS c4_1st,

COALESCE(opm.OPMRDB090, 0) AS c4_2nd,

COALESCE(h05.H05ROC005, 0) / 24.0 / h05.days_in_month AS c4_3rd,

  

-- ── Pygas Net ─────────────────────────────────────────────

CASE WHEN odm.ODMPPL019 IS NOT NULL

THEN GREATEST(

COALESCE(odm.ODMPPL019, 0)

- (COALESCE(odm.ODMPPL020, 0)

- (COALESCE(odm.ODMPPL054, 0)

+ COALESCE(odm.ODMPPL056, 0)) / 24.0), 0)

END AS pygasnet_1st,

CASE WHEN opm.OPMRDB091 IS NOT NULL

THEN GREATEST(

COALESCE(opm.OPMRDB091, 0)

- (COALESCE(opm.OPMRDB089, 0)

- COALESCE(opm.OPMRDB035, 0) - COALESCE(opm.OPMRDB036, 0)

- COALESCE(opm.OPMRDB037, 0) - COALESCE(opm.OPMRDB038, 0)), 0)

END AS pygasnet_2nd,

GREATEST(

CASE WHEN COALESCE(h05.H05ROC007, 0) > 0

THEN h05.H05ROC007 / 24.0 / h05.days_in_month

ELSE 0 END, 0) AS pygasnet_3rd,

  

-- ── CKB Production ────────────────────────────────────────

COALESCE(odm.ODMCKB001, 0) AS ckbprod_1st,

COALESCE(opm.OPMRDB030, 0) + COALESCE(opm.OPMRDB031, 0) AS ckbprod_2nd,

(COALESCE(h05.H05ROC014, 0) + COALESCE(h05.H05ROC015, 0))

/ 24.0 / h05.days_in_month AS ckbprod_3rd,

  

-- ── CKB to Boiler ─────────────────────────────────────────

COALESCE(odm.ODMCKB002, 0) AS ckbboi_1st,

COALESCE(opm.OPMRDB031, 0) AS ckbboi_2nd,

COALESCE(h05.H05ROC015, 0) / 24.0 / h05.days_in_month AS ckbboi_3rd,

  

-- ── Benzene ───────────────────────────────────────────────

COALESCE(odm.ODMPPL026, 0) AS benz_1st,

COALESCE(opm.OPMRDB040, 0) AS benz_2nd,

COALESCE(h05.H05ROC008, 0) / 24.0 / h05.days_in_month AS benz_3rd,

  

-- ── Toluene ───────────────────────────────────────────────

COALESCE(odm.ODMPPL027, 0) AS tol_1st,

COALESCE(opm.OPMRDB041, 0) AS tol_2nd,

COALESCE(h05.H05ROC009, 0) / 24.0 / h05.days_in_month AS tol_3rd,

  

-- ── C8+ ───────────────────────────────────────────────────

COALESCE(odm.ODMPPL028, 0) AS c8_1st,

COALESCE(opm.OPMRDB042, 0) AS c8_2nd,

COALESCE(h05.H05ROC010, 0) / 24.0 / h05.days_in_month AS c8_3rd,

  

-- ── Cmix ──────────────────────────────────────────────────

COALESCE(odm.ODMPPL065, 0) AS cmix_1st,

COALESCE(opm.OPMRDB079, 0) AS cmix_2nd,

COALESCE(h05.H05ROC284, 0) / 24.0 / h05.days_in_month AS cmix_3rd,

  

-- ── NA40 ──────────────────────────────────────────────────

COALESCE(odm.ODMPPL066, 0) AS na40_1st,

COALESCE(opm.OPMRDB094, 0) AS na40_2nd,

COALESCE(h05.H05ROC294, 0) / 24.0 / h05.days_in_month AS na40_3rd,

  

-- ── Others Production ─────────────────────────────────────

COALESCE(odm.ODMFPL076, 0) AS othprod_1st,

COALESCE(opm.OPMRDB032, 0) + COALESCE(opm.OPMRDB033, 0)

+ COALESCE(opm.OPMRDB045, 0) AS othprod_2nd,

(COALESCE(h05.H05ROC013, 0) + COALESCE(h05.H05ROC018, 0)

+ COALESCE(h05.H05ROC017, 0) + COALESCE(h05.H05ROC326, 0)

+ COALESCE(h05.H05ROC275, 0)) / 24.0 / h05.days_in_month AS othprod_3rd,

  

-- ── BTU % ─────────────────────────────────────────────────

COALESCE(odm.ODMPPL020, 0) / 90.0 * 100.0 AS btu_1st,

COALESCE(opm.OPMRDB089, 0) / 90.0 * 100.0 AS btu_2nd,

COALESCE(h05.H05ROC076, 0) / 90.0 * 100.0 AS btu_3rd

  

FROM (SELECT DISTINCT eba_date FROM src_daily_odm

UNION

SELECT DISTINCT eba_date FROM src_daily_opm) d

LEFT JOIN odm ON odm.eba_date = d.eba_date

LEFT JOIN opm ON opm.eba_date = d.eba_date

LEFT JOIN h05 ON h05.eba_date = DATE_TRUNC('MONTH', d.eba_date)

),

  
  

-- ─────────────────────────────────────────────────────────────

-- RESOLVE PRIORITY per KPI

-- ─────────────────────────────────────────────────────────────

kpi_resolved AS (

SELECT

p.*,

CASE WHEN p.ngl_1st > 0 THEN p.ngl_1st WHEN p.ngl_2nd > 0 THEN p.ngl_2nd ELSE p.ngl_3rd END AS r_ngl,

CASE WHEN p.pentane_1st > 0 THEN p.pentane_1st WHEN p.pentane_2nd > 0 THEN p.pentane_2nd ELSE p.pentane_3rd END AS r_pentane,

CASE WHEN p.othliq_1st > 0 THEN p.othliq_1st WHEN p.othliq_2nd > 0 THEN p.othliq_2nd ELSE p.othliq_3rd END AS r_othliq,

CASE WHEN p.raff1r_1st > 0 THEN p.raff1r_1st WHEN p.raff1r_2nd > 0 THEN p.raff1r_2nd ELSE p.raff1r_3rd END AS r_raff1r,

CASE WHEN p.raffii_1st > 0 THEN p.raffii_1st WHEN p.raffii_2nd > 0 THEN p.raffii_2nd ELSE p.raffii_3rd END AS r_raffii,

CASE WHEN p.lpg_1st > 0 THEN p.lpg_1st WHEN p.lpg_2nd > 0 THEN p.lpg_2nd ELSE p.lpg_3rd END AS r_lpg,

CASE WHEN p.propane_1st > 0 THEN p.propane_1st WHEN p.propane_2nd > 0 THEN p.propane_2nd ELSE p.propane_3rd END AS r_propane,

CASE WHEN p.ethane_1st > 0 THEN p.ethane_1st WHEN p.ethane_2nd > 0 THEN p.ethane_2nd ELSE p.ethane_3rd END AS r_ethane,

CASE WHEN p.othgas_1st > 0 THEN p.othgas_1st WHEN p.othgas_2nd > 0 THEN p.othgas_2nd ELSE p.othgas_3rd END AS r_othgas,

CASE WHEN p.pygasext_1st IS NOT NULL THEN p.pygasext_1st

WHEN p.pygasext_2nd IS NOT NULL THEN p.pygasext_2nd

ELSE p.pygasext_3rd END AS r_pygasext,

CASE WHEN p.btret_1st > 0 THEN p.btret_1st WHEN p.btret_2nd > 0 THEN p.btret_2nd ELSE p.btret_3rd END AS r_btret,

CASE WHEN p.c9_1st > 0 THEN p.c9_1st WHEN p.c9_2nd > 0 THEN p.c9_2nd ELSE p.c9_3rd END AS r_c9,

CASE WHEN p.h2_1st > 0 THEN p.h2_1st WHEN p.h2_2nd > 0 THEN p.h2_2nd ELSE p.h2_3rd END AS r_h2,

CASE WHEN p.fuelgas_1st > 0 THEN p.fuelgas_1st WHEN p.fuelgas_2nd > 0 THEN p.fuelgas_2nd ELSE p.fuelgas_3rd END AS r_fuelgas,

CASE WHEN p.c2_1st > 0 THEN p.c2_1st WHEN p.c2_2nd > 0 THEN p.c2_2nd ELSE p.c2_3rd END AS r_c2,

CASE WHEN p.c3_1st > 0 THEN p.c3_1st WHEN p.c3_2nd > 0 THEN p.c3_2nd ELSE p.c3_3rd END AS r_c3,

CASE WHEN p.c4_1st > 0 THEN p.c4_1st WHEN p.c4_2nd > 0 THEN p.c4_2nd ELSE p.c4_3rd END AS r_c4,

CASE WHEN p.pygasnet_1st IS NOT NULL THEN p.pygasnet_1st

WHEN p.pygasnet_2nd IS NOT NULL THEN p.pygasnet_2nd

ELSE p.pygasnet_3rd END AS r_pygasnet,

CASE WHEN p.ckbprod_1st > 0 THEN p.ckbprod_1st WHEN p.ckbprod_2nd > 0 THEN p.ckbprod_2nd ELSE p.ckbprod_3rd END AS r_ckbprod,

CASE WHEN p.ckbboi_1st > 0 THEN p.ckbboi_1st WHEN p.ckbboi_2nd > 0 THEN p.ckbboi_2nd ELSE p.ckbboi_3rd END AS r_ckbboi,

CASE WHEN p.benz_1st > 0 THEN p.benz_1st WHEN p.benz_2nd > 0 THEN p.benz_2nd ELSE p.benz_3rd END AS r_benz,

CASE WHEN p.tol_1st > 0 THEN p.tol_1st WHEN p.tol_2nd > 0 THEN p.tol_2nd ELSE p.tol_3rd END AS r_tol,

CASE WHEN p.c8_1st > 0 THEN p.c8_1st WHEN p.c8_2nd > 0 THEN p.c8_2nd ELSE p.c8_3rd END AS r_c8,

CASE WHEN p.cmix_1st > 0 THEN p.cmix_1st WHEN p.cmix_2nd > 0 THEN p.cmix_2nd ELSE p.cmix_3rd END AS r_cmix,

CASE WHEN p.na40_1st > 0 THEN p.na40_1st WHEN p.na40_2nd > 0 THEN p.na40_2nd ELSE p.na40_3rd END AS r_na40,

CASE WHEN p.othprod_1st > 0 THEN p.othprod_1st WHEN p.othprod_2nd > 0 THEN p.othprod_2nd ELSE p.othprod_3rd END AS r_othprod,

CASE WHEN p.btu_1st > 0 THEN p.btu_1st WHEN p.btu_2nd > 0 THEN p.btu_2nd ELSE p.btu_3rd END AS r_btu

FROM kpi_per_priority p

),

  
  

-- ─────────────────────────────────────────────────────────────

-- NAPHTHA ODM helper

-- liq_total_odm = Prod_ODM - Gas_ODM - Intermediate_ODM

-- naphtha_odm = liq_total_odm - NGL(priority) - Pentane(priority) - OthLiq(priority)

-- ─────────────────────────────────────────────────────────────

naphtha_derived AS (

SELECT

r.*,

(r.h2_odm_tph + r.fuelgas_odm + r.c2_odm + r.c3_odm + r.c4_odm

+ r.pygasnet_odm + r.ckbprod_odm + r.benz_odm + r.tol_odm + r.c8_odm

+ r.cmix_odm + r.na40_odm + r.othprod_odm

- r.raff1r_odm - r.raffii_odm - r.lpg_odm - r.propane_odm

- r.ethane_odm - r.othgas_odm

- r.pygasext_odm - r.btret_odm - r.c9_odm) AS liq_total_odm,

  

(r.h2_odm_tph + r.fuelgas_odm + r.c2_odm + r.c3_odm + r.c4_odm

+ r.pygasnet_odm + r.ckbprod_odm + r.benz_odm + r.tol_odm + r.c8_odm

+ r.cmix_odm + r.na40_odm + r.othprod_odm

- r.raff1r_odm - r.raffii_odm - r.lpg_odm - r.propane_odm

- r.ethane_odm - r.othgas_odm

- r.pygasext_odm - r.btret_odm - r.c9_odm)

- r.r_ngl - r.r_pentane - r.r_othliq AS naphtha_odm

FROM kpi_resolved r

)

  
  

-- ─────────────────────────────────────────────────────────────

-- FINAL SELECT

-- ─────────────────────────────────────────────────────────────

SELECT

n.eba_date,

  

-- ── Sub-components ────────────────────────────────────────

n.r_ngl AS ngl_tph,

n.r_pentane AS pentane_tph,

n.r_othliq AS others_liquid_tph,

n.r_raff1r AS raff1r_tph,

n.r_pygasext AS pygas_external_tph,

  

-- ── Naphtha ───────────────────────────────────────────────

CASE

WHEN n.odm_prod_present = 1 THEN n.naphtha_odm

WHEN n.naphtha_2nd > 0 THEN n.naphtha_2nd

ELSE n.naphtha_3rd

END AS naphtha_tph,

  

-- ── Remaining raw KPIs ────────────────────────────────────

n.r_raffii AS raffii_tph,

n.r_lpg AS lpg_tph,

n.r_propane AS propane_tph,

n.r_ethane AS ethane_tph,

n.r_othgas AS others_gas_tph,

n.r_btret AS bt_return_tph,

n.r_c9 AS c9plus_tph,

n.r_h2 AS h2_sale_nm3h,

n.r_fuelgas AS fuel_gas_tph,

n.r_c2 AS ethylene_tph,

n.r_c3 AS propylene_tph,

n.r_c4 AS mixed_c4_tph,

n.r_pygasnet AS pygas_net_tph,

n.r_ckbprod AS ckb_prod_tph,

n.r_ckbboi AS ckb_boiler_tph,

n.r_benz AS benzene_tph,

n.r_tol AS toluene_tph,

n.r_c8 AS c8plus_tph,

n.r_cmix AS cmix_tph,

n.r_na40 AS na40_tph,

n.r_othprod AS others_prod_tph,

n.r_btu AS btu_pct,

  

-- ══════════════════════════════════════════════════════════

-- DERIVED SUMMARY KPIs

-- ══════════════════════════════════════════════════════════

  

-- ── Liquid Consumption ────────────────────────────────────

CASE

WHEN n.odm_prod_present = 1 THEN n.liq_total_odm

WHEN n.naphtha_2nd > 0 THEN n.naphtha_2nd + n.r_ngl + n.r_pentane + n.r_othliq

ELSE n.naphtha_3rd + n.r_ngl + n.r_pentane + n.r_othliq

END AS liquid_consumption_tph,

  

-- ── Gas Consumption ───────────────────────────────────────

n.r_raff1r + n.r_raffii + n.r_lpg + n.r_propane + n.r_ethane + n.r_othgas

AS gas_consumption_tph,

  

-- ── Intermediate Consumption ──────────────────────────────

n.r_pygasext + n.r_btret + n.r_c9 AS intermediate_consumption_tph,

  

-- ── Feed Consumption ──────────────────────────────────────

CASE

WHEN n.odm_prod_present = 1 THEN n.liq_total_odm

WHEN n.naphtha_2nd > 0 THEN n.naphtha_2nd + n.r_ngl + n.r_pentane + n.r_othliq

ELSE n.naphtha_3rd + n.r_ngl + n.r_pentane + n.r_othliq

END

+ n.r_raff1r + n.r_raffii + n.r_lpg + n.r_propane + n.r_ethane + n.r_othgas

+ n.r_pygasext + n.r_btret + n.r_c9 AS feed_consumption_tph,

  

-- ── Production Total ──────────────────────────────────────

n.r_h2 / 11125.0 + n.r_fuelgas + n.r_c2 + n.r_c3 + n.r_c4

+ n.r_pygasnet + n.r_ckbprod + n.r_benz + n.r_tol + n.r_c8

+ n.r_cmix + n.r_na40 + n.r_othprod AS production_total_tph,

  

-- ── Balance = Production - Feed ───────────────────────────

(n.r_h2 / 11125.0 + n.r_fuelgas + n.r_c2 + n.r_c3 + n.r_c4

+ n.r_pygasnet + n.r_ckbprod + n.r_benz + n.r_tol + n.r_c8

+ n.r_cmix + n.r_na40 + n.r_othprod)

-

(CASE

WHEN n.odm_prod_present = 1 THEN n.liq_total_odm

WHEN n.naphtha_2nd > 0 THEN n.naphtha_2nd + n.r_ngl + n.r_pentane + n.r_othliq

ELSE n.naphtha_3rd + n.r_ngl + n.r_pentane + n.r_othliq

END

+ n.r_raff1r + n.r_raffii + n.r_lpg + n.r_propane + n.r_ethane + n.r_othgas

+ n.r_pygasext + n.r_btret + n.r_c9) AS balance_tph,

  

-- ── %C2 Yield = (Liquid + Gas) / Ethylene ─────────────────

CASE

WHEN n.r_c2 > 0

THEN (

CASE

WHEN n.odm_prod_present = 1 THEN n.liq_total_odm

WHEN n.naphtha_2nd > 0 THEN n.naphtha_2nd + n.r_ngl + n.r_pentane + n.r_othliq

ELSE n.naphtha_3rd + n.r_ngl + n.r_pentane + n.r_othliq

END

+ n.r_raff1r + n.r_raffii + n.r_lpg + n.r_propane + n.r_ethane + n.r_othgas

) / n.r_c2

ELSE NULL

END AS c2_yield_pct,

  

-- ── %Utilization (Olefins) = Ethylene / 110.5 x 100 ──────

CASE

WHEN n.r_c2 > 0 THEN n.r_c2 / 110.5 * 100.0

ELSE NULL

END AS olefins_utilization_pct,

  

-- ── Source tracking ───────────────────────────────────────

CASE WHEN n.ngl_1st > 0 THEN '1_ODM' WHEN n.ngl_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS ngl_src,

CASE WHEN n.pentane_1st > 0 THEN '1_ODM' WHEN n.pentane_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS pentane_src,

CASE WHEN n.othliq_1st > 0 THEN '1_ODM' WHEN n.othliq_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS others_liquid_src,

CASE WHEN n.odm_prod_present = 1 THEN '1_ODM' WHEN n.naphtha_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS naphtha_src,

CASE WHEN n.raff1r_1st > 0 THEN '1_ODM' WHEN n.raff1r_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS raff1r_src,

CASE WHEN n.raffii_1st > 0 THEN '1_ODM' WHEN n.raffii_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS raffii_src,

CASE WHEN n.lpg_1st > 0 THEN '1_ODM' WHEN n.lpg_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS lpg_src,

CASE WHEN n.propane_1st > 0 THEN '1_ODM' WHEN n.propane_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS propane_src,

CASE WHEN n.ethane_1st > 0 THEN '1_ODM' WHEN n.ethane_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS ethane_src,

CASE WHEN n.othgas_1st > 0 THEN '1_ODM' WHEN n.othgas_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS others_gas_src,

CASE WHEN n.pygasext_1st IS NOT NULL THEN '1_ODM' WHEN n.pygasext_2nd IS NOT NULL THEN '2_OPM' ELSE '3_H05' END AS pygas_external_src,

CASE WHEN n.btret_1st > 0 THEN '1_ODM' WHEN n.btret_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS bt_return_src,

CASE WHEN n.c9_1st > 0 THEN '1_ODM' WHEN n.c9_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS c9plus_src,

CASE WHEN n.h2_1st > 0 THEN '1_ODM' WHEN n.h2_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS h2_sale_src,

CASE WHEN n.fuelgas_1st > 0 THEN '1_ODM' WHEN n.fuelgas_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS fuel_gas_src,

CASE WHEN n.c2_1st > 0 THEN '1_ODM' WHEN n.c2_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS ethylene_src,

CASE WHEN n.c3_1st > 0 THEN '1_ODM' WHEN n.c3_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS propylene_src,

CASE WHEN n.c4_1st > 0 THEN '1_ODM' WHEN n.c4_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS mixed_c4_src,

CASE WHEN n.pygasnet_1st IS NOT NULL THEN '1_ODM' WHEN n.pygasnet_2nd IS NOT NULL THEN '2_OPM' ELSE '3_H05' END AS pygas_net_src,

CASE WHEN n.ckbprod_1st > 0 THEN '1_ODM' WHEN n.ckbprod_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS ckb_prod_src,

CASE WHEN n.ckbboi_1st > 0 THEN '1_ODM' WHEN n.ckbboi_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS ckb_boiler_src,

CASE WHEN n.benz_1st > 0 THEN '1_ODM' WHEN n.benz_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS benzene_src,

CASE WHEN n.tol_1st > 0 THEN '1_ODM' WHEN n.tol_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS toluene_src,

CASE WHEN n.c8_1st > 0 THEN '1_ODM' WHEN n.c8_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS c8plus_src,

CASE WHEN n.cmix_1st > 0 THEN '1_ODM' WHEN n.cmix_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS cmix_src,

CASE WHEN n.na40_1st > 0 THEN '1_ODM' WHEN n.na40_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS na40_src,

CASE WHEN n.othprod_1st > 0 THEN '1_ODM' WHEN n.othprod_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS others_prod_src,

CASE WHEN n.btu_1st > 0 THEN '1_ODM' WHEN n.btu_2nd > 0 THEN '2_OPM' ELSE '3_H05' END AS btu_src

  

FROM naphtha_derived AS n

ORDER BY n.eba_date
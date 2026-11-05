
WITH base AS (

SELECT

v.*,

RIGHT(v.MOType, 2) AS CodeType,

CONCAT_WS('', RIGHT(v.MOType, 2), v.ActType) AS TypeKey -- [FIX 6]

FROM chemext_fabrics_rmtlakesql.bi_pm.vmoconclusion v

),

  

flagged AS (

SELECT

b.*,

  

CASE

WHEN b.MOUsrStatus IN ('INIT','INPR','WMAT','WMAN',

'RSCH','WAQC','WAPR','WTPR','PLAN','REDY')

THEN 'Active Backlog'

WHEN b.MOUsrStatus IN ('WPSD','WPCN','WTPO')

THEN 'Work Uncontrol'

ELSE NULL

END AS BacklogGroup,

  

CASE

WHEN b.MTPNo IS NOT NULL AND b.MTPNo != ''

THEN CAST(b.BasicEDate AS DATE)

ELSE CAST(b.CreateDate AS DATE)

END AS DueDateBasis,

  

CASE

WHEN b.MTPNo IS NOT NULL AND b.MTPNo != '' THEN 'BasicEDate (from MTP)'

ELSE 'CreateDate (ad hoc)'

END AS DueDateSource,

  

CASE

WHEN b.PlannerGrp IN ('SFT','AM1','AM2','OP1') THEN 'Y'

ELSE 'N'

END AS IsPlannerExcluded

  

FROM base b

),

iar AS (

SELECT

TRIM(mono) AS MONo,

COUNT(*) AS IAR_Count

FROM chemext_chemrydbwh01_k2_chemworkflow01.dbo.vmtiartrnfordw

WHERE TRIM(mono) RLIKE '^[0-9]{12}$'

GROUP BY TRIM(mono)

),

  

withbacklogsflagged AS (

SELECT

f.*,

c.CompanyName,

c.FullCompanyName,

  

CASE

WHEN f.DueDateBasis <= last_day(current_date()) THEN 'Y'

ELSE 'N'

END AS IsDue,

  

CASE

WHEN f.BacklogGroup IS NULL THEN 'N'

WHEN f.IsPlannerExcluded = 'Y' THEN 'N'

WHEN f.ComCode IS NULL OR f.ComCode = '' THEN 'N'

WHEN f.BacklogGroup = 'Work Uncontrol' THEN 'Y'

WHEN f.DueDateBasis <= last_day(current_date()) THEN 'Y'

ELSE 'N'

END AS IsBacklog,

  

CASE

WHEN f.BacklogGroup IS NULL THEN 'Status not open'

WHEN f.IsPlannerExcluded = 'Y' THEN 'Planner group excluded'

WHEN f.ComCode IS NULL OR f.ComCode = '' THEN 'No company code'

WHEN f.BacklogGroup = 'Active Backlog'

AND f.DueDateBasis > last_day(current_date()) THEN 'Not yet due'

ELSE NULL

END AS BacklogExcludeReason,

  

CASE f.CodeType

WHEN '31' THEN 'Preventive Maintenance (PM)'

WHEN '30' THEN 'Corrective Maintenance (CM)'

WHEN '33' THEN 'Cleaning Maintenance (CL)'

WHEN '34' THEN 'Modify/Improvement Maintenance (MO/IM)'

WHEN '32' THEN 'Service Maintenance (SM)'

WHEN '40' THEN 'Turnaround (TA)'

ELSE 'UNMAPPED'

END AS OrderType,

  

CASE

WHEN f.TypeKey IN ('31Z01','31Z02') THEN 'PM Cost Routine'

WHEN f.TypeKey IN ('31Z03','31Z04','31Z06') THEN 'PM Cost Inspection'

WHEN f.TypeKey = '31Z05' THEN 'PM Condition Base'

WHEN f.TypeKey IN ('30Z41','30Z44','30Z46','30Z48',

'30Z49','30Z50','30Z52') THEN 'Breakdown Cost'

WHEN f.TypeKey IN ('30Z43','30Z45','30Z47') THEN 'Eq. Wear by Process'

WHEN f.TypeKey IN ('30Z42','30Z51') THEN 'Non-Process & Eq Cost'

WHEN f.TypeKey IN ('33Z61','33Z62','33Z63') THEN 'Cleaning Cost'

WHEN f.TypeKey IN ('34Z21','34Z22','34Z23','34Z24',

'34Z25','34Z26','34Z27','34Z28') THEN 'Improvement Cost'

WHEN f.TypeKey = '32Z71' THEN 'Service'

WHEN f.TypeKey = '40Z81' THEN 'TA'

ELSE 'UNMAPPED'

END AS TypeCost,

  

CASE WHEN iar.MONo IS NOT NULL THEN 'Y' ELSE 'N' END AS HasIAR,

COALESCE(iar.IAR_Count, 0) AS IAR_Count

  

FROM flagged f

  

LEFT JOIN (

SELECT

company_code AS ComCode,

MAX(company_name) AS CompanyName,

MAX(full_company_name) AS FullCompanyName

FROM chemext_fabrics_rmtlakedb.dbo.MS_CAT_Company_refined

GROUP BY company_code

) c ON c.ComCode = f.ComCode

  

LEFT JOIN iar ON iar.MONo = f.MONo

)

  

SELECT *

FROM withbacklogsflagged

WHERE UPPER(CompanyName) = 'ROC'

AND year(DueDateBasis) >= year(current_date())
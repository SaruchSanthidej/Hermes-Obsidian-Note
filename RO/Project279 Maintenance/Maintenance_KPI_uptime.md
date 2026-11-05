SELECT

k.primary_key,

k.count_pct_uptime_loss,

k.bu1,

k.bu2,

k.plant,

k.date,

k.month,

k.year,

k.problem_case_name,

k.fl_no,

k.fl_name,

k.eq_no,

k.eq_group,

k.object_type,

k.eq_class,

k.shutdown_datetime,

k.startup_datetime,

k.department,

k.hrs_loss,

k.opportunity_loss_ton,

k.uptime_loss_by_bu_pct,

k.uptime_loss_by_rmt_pct,

k.mt_cost,

k.opportunity_loss_baht,

k.epr,

k.rca,

  

CASE k.sd_type

WHEN 'Eq' THEN 'Total Plant Shutdown from Equipment (นับ case นับ uptime)'

WHEN 'OP' THEN 'Total Plant Shutdown from Operation (ไม่นับ performance)'

WHEN 'Eq&OP' THEN 'Total Plant Shutdown from Equipment and Operation (ไม่นับ performance)'

WHEN 'Ext.' THEN 'Total Plant Shutdown from External (ไม่นับ performance)'

WHEN 'Int.' THEN 'Total Plant Shutdown from Internal plant (นับ case นับ uptime)'

WHEN 'DLSD' THEN 'Delay Start Up. (ไม่นับ case แต่นับ uptime)'

WHEN 'DLSD OP' THEN 'Delay Start Up from operation (ไม่นับ case ไม่นับ performance)'

WHEN 'FurnaceSD' THEN 'Furnace shutdown from Equipment (ไม่นับ case แต่นับ uptime)'

WHEN 'Turndown' THEN 'Turndown, Loaddown, Speedloss from Equipment (ไม่นับ case แต่นับ uptime)'

WHEN 'Turndown Eq&OP' THEN 'Turndown, Loaddown, Speedloss from Equipment and Operation (ไม่นับ case ไม่นับ uptime)'

WHEN 'Eq_NFL' THEN 'Total Plant Shutdown from Equipment Non Focus Line (ไม่นับ case ไม่นับ uptime)'

WHEN 'Turndown Eq_NFL' THEN 'Turndown, Loaddown, Speedloss from Equipment (ไม่นับ case ไม่นับ uptime)'

ELSE NULL

END AS sd_type_desc,

  

CASE

WHEN k.epr IN (

SELECT RequestNo

FROM chemext_fabrics_rmtlakesql.dbo.mteprtrncorrectiveActionForDW

) THEN 'CA'

WHEN k.epr IN (

SELECT RequestNo

FROM chemext_fabrics_rmtlakesql.dbo.mteprtrnpreventiveActionForDW

) THEN 'PA'

ELSE NULL

END AS capa

  

FROM chemext_fabrics_rmtlakedb.dbo.ms_kpi_uptime k
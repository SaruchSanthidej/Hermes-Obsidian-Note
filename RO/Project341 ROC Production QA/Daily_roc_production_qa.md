SELECT

PIDate,

pi_day,

pi_month,

ORU_Ethane,

CpK_C2,

ORU_Propane,

CpK_C3,

`ORU_1_3-BD`,

BZ,

TL,

CKB,

Cmix_RON,

Cmix_Aro,

Cmix_Bz,

Cmix_NFM,

NA40_RON,

NA40_Bz,

NA40_RVP

FROM chemlake_uc.chemlake_raw_qa.daily_roc_production_qa

ORDER BY PIDate

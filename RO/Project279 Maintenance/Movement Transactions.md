SELECT * EXCEPT (postdate),
       postdate AS lastmovedate
FROM chemext_fabrics_rmtlakesql.bi_pm.vmovement
WHERE StorageLoc = 'SP'
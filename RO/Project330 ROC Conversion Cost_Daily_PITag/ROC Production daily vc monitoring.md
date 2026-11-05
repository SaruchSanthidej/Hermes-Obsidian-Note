

WITH src AS (
  SELECT
    Cycle,
    MonthNo,
    Company,
    MCSC,
    InputType,
    Unit,
    InputValue
  FROM chemlake_uc.usr.vchembi_fct_ole_mbr_barco_data_input
  WHERE `Case` = 'Normal'
    AND DocType = 'VC'
    AND upper(trim(Company)) = 'ROC'
    AND MCSC = 'MC'
    AND InputType LIKE 'Conversion Cost%'
),

cyc_parts AS (
  SELECT DISTINCT
    Cycle,
    regexp_extract(Cycle, '^([A-Za-z0-9]+)_', 1) AS CycPrefix,
    regexp_replace(Cycle, '^[A-Za-z0-9]+_', '') AS CycRest
  FROM src
),

cycle_dt AS (
  SELECT
    Cycle,
    date_add(
      CASE length(CycRest)
        WHEN 10 THEN to_date(CycRest)
        WHEN 7 THEN to_date(concat(CycRest, '-01'))
        WHEN 4 THEN to_date(concat(CycRest, '-01-01'))
      END,
      CASE WHEN CycPrefix = 'W3' THEN 14 ELSE 0 END
    ) AS CycleDate,
    CASE CycPrefix
      WHEN 'W' THEN 4
      WHEN 'W3' THEN 3
      WHEN 'W1' THEN 2
      WHEN '18M' THEN 1
      ELSE 0
    END AS CyclePrio
  FROM cyc_parts
),

px AS (
  SELECT
    Cycle,
    MonthNo,
    Company,
    MCSC,

    MAX(
      CASE
        WHEN InputType = 'Conversion Cost (Electricity)'
         AND Unit = 'THB/KwH'
        THEN InputValue
      END
    ) * 1000 AS elec_thb_per_mwh,

    MAX(
      CASE
        WHEN InputType = 'Conversion Cost (Fuel)'
         AND Unit = 'THB/MMKCAL'
        THEN InputValue
      END
    ) AS fuel_thb_per_mmkcal,

    MAX(
      CASE
        WHEN InputType = 'Conversion Cost (Nitrogen)'
         AND Unit LIKE 'THB%'
        THEN InputValue
      END
    ) AS n2_thb_per_nm3

  FROM src
  GROUP BY
    Cycle,
    MonthNo,
    Company,
    MCSC
),

tag AS (
SELECT
    t.`date` AS d,
    date_format(t.`date`, 'yyyy-MM') AS MonthNo,
    t.`JI-1-301-1_PV` As raw_tag_value_elec_mwph_tag_JI_1_301_1_PV,
    t.`JI-1-301-2_PV` As raw_tag_value_elec_mwph_tag_JI_1_301_2_PV,
    t.`Raw_Water__m3/h_` AS raw_tag_value_water_m3ph,
    t.`Electricity__MW_` AS raw_tag_value_elec_mwph,
    t.`Nitrogen_total__Nm3/h_` AS raw_tag_value_n2_total_nm3ph,
    t.`Nitrogen_from_tag__Nm3/h_` AS raw_tag_value_n2_from_tag_nm3ph,
    t.`Fuel_Gas__tph_` AS raw_tag_value_fuel_tph,
    e.ROC_FEEDER1 as roc_feed_1_factor,
    e.ROC_FEEDER2 as roc_feed_2_factor,
    e.Raw_Water_EE as ee_used_for_raw_water_factor,

    e.*,

    greatest(
        coalesce((t.`Raw_Water__m3/h_` + t.FIC2111_PV) * 0.85, 0),
        0
    ) AS water_m3ph,

    t.`JI-1-301-1_PV` * e.ROC_FEEDER1 + t.`JI-1-301-2_PV` * e.ROC_FEEDER2 + e.Raw_Water_EE AS elec_mwph,

    greatest(
        coalesce(
            t.`Nitrogen_total__Nm3/h_`,
            t.`Nitrogen_from_tag__Nm3/h_`,
            0
        ),
        0
    ) AS n2_nm3ph,

    CASE
        WHEN t.`Nitrogen_total__Nm3/h_` IS NOT NULL THEN 'total (tag+BIG)'
        ELSE 'tag only'
    END AS n2_source,

    CASE
        WHEN coalesce(t.`Fuel_Gas__tph_`, 0) < 1e-6 THEN 0
        ELSE t.`Fuel_Gas__tph_`
    END AS fuel_tph

FROM chemlake_uc.chemlake_curated_production.daily_vc_monitoring t left join chemext_fabrics_chemlakedb.dbo.ee_factor e on e.Date = date_format(t.date, 'MMM yyyy'))
,

cand AS (
  SELECT
    g.*,
    p.Cycle,
    c.CycleDate,
    p.elec_thb_per_mwh,
    p.fuel_thb_per_mmkcal,
    p.n2_thb_per_nm3,

    ROW_NUMBER() OVER (
      PARTITION BY g.d
      ORDER BY
        c.CycleDate DESC,
        c.CyclePrio DESC
    ) AS rn

  FROM tag g

  INNER JOIN px p
    ON p.MonthNo = g.MonthNo
   AND upper(trim(p.Company)) = 'ROC'
   AND p.MCSC = 'MC'

  INNER JOIN cycle_dt c
    ON c.Cycle = p.Cycle
   AND c.CycleDate <= g.d

  /* Consider only price cycles where all needed utility prices exist */
  WHERE coalesce(p.elec_thb_per_mwh, 0) <> 0
    AND coalesce(p.fuel_thb_per_mmkcal, 0) <> 0
    AND coalesce(p.n2_thb_per_nm3, 0) <> 0
)

SELECT
  /* Date and applied price cycle */
  d AS `date`,
  Cycle AS price_cycle,
  CycleDate AS cycle_date,
  n2_source,

  /* =========================================================
     Raw source-tag values: exactly as stored in source table
     ========================================================= */
  raw_tag_value_water_m3ph,
  raw_tag_value_elec_mwph_tag_JI_1_301_1_PV,
  raw_tag_value_elec_mwph_tag_JI_1_301_2_PV,

  raw_tag_value_n2_total_nm3ph,
  raw_tag_value_n2_from_tag_nm3ph,
  raw_tag_value_fuel_tph,

  /* =========================================================
     Adjusted hourly values used in cost calculation
     ========================================================= */
  elec_mwph,
  n2_nm3ph,
  fuel_tph,
  water_m3ph,
  roc_feed_1_factor,
  roc_feed_2_factor,
  ee_used_for_raw_water_factor,

  /* Daily consumption */
  elec_mwph * 24 AS elec_mwh_day,
  n2_nm3ph * 24 AS n2_nm3_day,
  fuel_tph * 24 AS fuel_ton_day,
  fuel_tph * 24 * 60 * 0.252 AS fuel_mmkcal_day,
  water_m3ph * 24 AS water_m3_day,

  /* Applied price rates */
  elec_thb_per_mwh,
  fuel_thb_per_mmkcal,
  n2_thb_per_nm3,
  16.5 AS water_thb_per_m3,

  /* Daily cost by utility, in million THB */
  elec_mwph * 24 * elec_thb_per_mwh / 1000000
    AS electricity_million_thb,

  n2_nm3ph * 24 * n2_thb_per_nm3 / 1000000
    AS nitrogen_million_thb,

  fuel_tph * 24 * 60 * 0.252 * fuel_thb_per_mmkcal / 1000000
    AS fuel_gas_million_thb,

  water_m3ph * 24 * 16.5 / 1000000
    AS raw_water_million_thb,

  /* Total daily variable cost, in million THB */
  (
      elec_mwph * 24 * elec_thb_per_mwh
    + n2_nm3ph * 24 * n2_thb_per_nm3
    + fuel_tph * 24 * 60 * 0.252 * fuel_thb_per_mmkcal
    + water_m3ph * 24 * 16.5
  ) / 1000000 AS vc_total_million_thb

FROM cand
WHERE rn = 1
ORDER BY `date` desc
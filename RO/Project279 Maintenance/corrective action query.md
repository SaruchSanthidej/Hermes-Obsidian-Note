SELECT

RequestNo as eprno,

ActionByName,

CauseDescription,

DueDate AS CounterMeasureDueDate,

CounterMeasure,

Result AS CounterMeasureStatusResult,

ResultDate AS CounterMeasureStatusResultDate,

Status AS CounterMeasureStatus,

ProblemCategory

FROM chemext_chemrydbwh01_k2_chemworkflow01.dbo.vMtEPRTrnCorrectiveActionForDW;
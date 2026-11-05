
SELECT

RequestNo AS eprno,

Requester,

CreateDate,

IncidentDate AS CaseDate,

SubjectProblem,

Status AS PreventiveActionStatus,

Item,

PreventiveActionItemName,

Content AS PreventiveActionActivities,

DueDate AS PreventiveActionDueDate,

ActionByName AS PreventiveActionBy,

Result AS PreventiveActionDueDateResult,

ResultDate AS PreventiveActionResultDate

FROM chemext_chemrydbwh01_k2_chemworkflow01.dbo.vMtEPRTrnPreventiveActionForDW
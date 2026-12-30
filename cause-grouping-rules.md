# How reasons were grouped into causes

Each reason is tested against the rules in order, and the first match wins. The exact text patterns are in the "Cause rules" sheet of the workbook.

| Order | Cause | What it covers |
|---|---|---|
| 1 | Driver choice or not specified | Report says it was a precaution, a planned stop, end of testing, or driver discretion, with no fault named |
| 2 | Perception | Stated root cause is detection of objects, lanes or traffic lights |
| 3 | Planning and driving | Stated root cause is trajectory calculation, or the car sat badly in its lane |
| 4 | Localization or map | Lost position, or missing or wrong map |
| 5 | Hardware fault | Hardware fault named |
| 6 | Software or system fault | Software, computing, timing, communication or vehicle-health fault |
| 7 | Prediction | Wrongly predicted what another road user would do |
| 8 | Perception | Failed to see, or misread, something around the car |
| 9 | Road, weather or other road users | Outside event: blocked path, weather, or another road user, with no system error named |
| 10 | Planning and driving | The car chose or carried out a poor path, speed, gap, lane position or manoeuvre |
| 11 | Driver choice or not specified | Nothing above matched, or the report only says the behaviour was unwanted |

## Totals, 2024 annual reports

| Cause | Handovers | Share |
|---|---|---|
| Planning and driving | 635 | 35.8% |
| Software or system fault | 377 | 21.3% |
| Perception | 255 | 14.4% |
| Driver choice or not specified | 209 | 11.8% |
| Prediction | 174 | 9.8% |
| Hardware fault | 64 | 3.6% |
| Road, weather or other road users | 45 | 2.5% |
| Localization or map | 14 | 0.8% |

## Judgement calls

- When a report states a root cause, that wins over the rest of the text.
- aiMotive often writes "object, lane detection or other issue". These count as Perception, though the wording leaves room for doubt.
- Ghost Autonomy lane-placement reports count as Planning and driving. Their text mentions the driver's own perception, not a fault in the car's perception.
- Waymo's "unwanted maneuver", May Mobility's "undesirable vehicle behavior" and Ghost Autonomy's "unexpected behavior of the system" are too vague to name a cause. They count as Driver choice or not specified.
- May Mobility's "drop in vehicle health" counts as Software or system fault, though it could include hardware.

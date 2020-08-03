# Table Valued Functions Documentation
## How to write particular arguments


* Underlying source => TABLE(\<source\>) (e.g. `TABLE(e)`)
* Time field => DESCRIPTION(\<time_field\>) (e.g. `DESCRIPTOR(e.time)`)
* Expression: any other value like integer constant, interval => no changes (e.g. `5`, `INTERVAL 1 SECOND`)

## Table of Contents
* [range](#range)
* [tumble](#tumble)
* [watermark generator: maximal difference](#watermark-generator-maximal-difference)
* [watermark generator: percentile](#watermark-generator-percentile)

---

## range
### Calling
range(range_start => \<int\>, range_end => \<int\>)
### Description
Returns a list of numbers from range_start inclusive to range_end exclusive. The field name of the number will be i.
### Example
`SELECT * FROM range(range_start => 1, range_end => 5) r`

---

## tumble
### Calling
tumble(source => \<Source\>, time_field => \<Descriptor\>, window_length => \<interval\>, offset => \<interval\>)
### Description
Adds window_start and window_end of the record, based on which window the time_field value falls into. The source may be specified as a subquery or as TABLE(tablename), and the time_field should be specified as DESCRIPTOR(field_name).
### Example
```
WITH
     with_tumble AS (SELECT * FROM tumble(
                     source=>TABLE(events),
                     time_field=>DESCRIPTOR(e.time),
                     window_length=> INTERVAL 1 MINUTE,
                     offset => INTERVAL 0 SECONDS) e),
SELECT e.team, COUNT(*) as goals
FROM with_tumble e
GROUP BY e.team
TRIGGER COUNTING 100, ON WATERMARK
```

---

## watermark generator: maximal difference
### Calling
max_diff_watermark(source => \<Source\>, time_field => \<Descriptor\>, offset => \<interval\>)
### Description
Creating standard watermark that stores watermark value of `<maximal record event time> - given offset.`
### Example
```
WITH
     with_watermark AS (SELECT * FROM max_diff_watermark(
                        source=>TABLE(events),
                        time_field=>DESCRIPTOR(time)),
                        offset=>INTERVAL 5 SECONDS) e),
SELECT e.team, COUNT(*) as goals
FROM with_watermark e
GROUP BY e.team
TRIGGER COUNTING 100, ON WATERMARK
```

---

## watermark generator: percentile
### Calling
percentile_watermark(source => \<Source\>, time_field => \<Descriptor\>, events => \<int\>, percentile => \<float\>, frequency => \<int\>)
### Description
Creating percentile watermark that stores watermark value based on percentile of event_times of recently seen events.
Fields explanation:


* `events` (must be positive) - represents amount of (most recent) events stored
* `percentile` (must be positive and less than 100.0) - represents percentile of recently stored events that are BIGGER than watermark value. 
	Ex. if percentile = 35 then 35% of events stored must be bigger than watermark value, so watermark position is at 65th percentile of events stored (in sorted way)
* `frequency` (must be positive) - represents amount of events to be seen before initiating next watermark update

### Example
```
WITH
     with_watermark AS (SELECT * FROM percentile_watermark(
                        source=>TABLE(events),
                        time_field=>DESCRIPTOR(time)) e),
                        events=>5,
                        percentile=>30.0,
                        frequency=>2) e),
SELECT e.team, COUNT(*) as goals
FROM with_watermark e
GROUP BY e.team
TRIGGER COUNTING 100, ON WATERMARK
```
Process finished with exit code 0

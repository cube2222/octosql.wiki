# Table Valued Functions Documentation
### Example: SELECT * FROM range(range_start => 1, range_end => 5) r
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

---

## tumble
### Calling
tumble(source => \<Source\>, time_field => \<Descriptor\>, window_length => \<interval\>, offset => \<interval\>)
### Description
Adds window_start and window_end of the record, based on which window the time_field value falls into. The source may be specified as a subquery or as TABLE(tablename), and the time_field should be specified as DESCRIPTOR(field_name).

---

## watermark generator: maximal difference
### Calling
max_diff_watermark(source => \<Source\>, time_field => \<Descriptor\>, offset => \<interval\>)
### Description
Creating standard watermark that stores watermark value of `<maximal record event time> - given offset`.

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


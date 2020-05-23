# Trigger Documentation
## Table of Contents
* [counting trigger](#counting-trigger)
* [delay trigger](#delay-trigger)
* [multitrigger](#multitrigger)
* [watermark trigger](#watermark-trigger)

---

## Counting Trigger
### Description
Triggers after receiving number of records specified in its argument
### Arguments


* `fireEvery`: frequency of firing


---

## Delay Trigger
### Description
Every record it receives got send time equal to `clock() + delay`.
Triggers every record that has send time smaller than time returned by `clock()`.
### Arguments


* `delay`: duration added to every record received
* `clock`: function returning time


---

## Multitrigger
### Description
Operates on combination of all underlying triggers at once
### Arguments


* `triggers`: underlying triggers


---

## Watermark Trigger
### Description
Triggers every record that has event time smaller than watermark value.
### Arguments




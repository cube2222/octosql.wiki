# Aggregate Documentation
## Table of Contents
* [avg](#avg)
* [avg_distinct](#avg_distinct)
* [count](#count)
* [count_distinct](#count_distinct)
* [first](#first)
* [key](#key)
* [last](#last)
* [max](#max)
* [min](#min)
* [sum](#sum)
* [sum_distinct](#sum_distinct)

---

## avg
### Description
Works like [sum](#sum) and [count](#count) combined

---

## avg_distinct
### Description
Works like [avg](#avg), only taking into account distinct elements per group.

---

## count
### Description
Counts elements in the group.

---

## count_distinct
### Description
Works like [count](#count), only taking into account distinct elements per group.

---

## first
### Description
Takes the first received element in the group.

---

## key
### Description
Stores aggregated key

---

## last
### Description
Takes the last received element in the group.

---

## max
### Description
Takes the maximum element in the group. Works with any type.

---

## min
### Description
Takes the minimum element in the group. Works with any type.

---

## sum
### Description
Sums Floats, Ints or Durations in the group. You may not mix types.

---

## sum_distinct
### Description
Works like [sum](#sum), only taking into account distinct elements per group.
Example: SELECT * FROM range(range_start => 1, range_end => 5) r
## range
### Calling


* range(range_start => \<int\>, range_end => \<int\>)

### Description
Returns a list of numbers from range_start inclusive to range_end exclusive. The field name of the number will be i.

---

## tumble
### Calling


* tumble(source => \<Source\>, time_field => \<Descriptor\>, window_length => \<interval\>, offset => \<interval\>)

### Description
Adds window_start and window_end of the record, based on which window the time_field value falls into. The source may be specified as a subquery or as TABLE(tablename), and the time_field should be specified as DESCRIPTOR(field_name).
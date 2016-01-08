Once your clients are generating data to Octopus, you should be able to query various data out of it.
This pages describes the simple query interfaces to achieve that goal.

### A few syntax
***
#### Time Range Expression Syntax

All timestamps are **unix milliseconds from epoch**.

An example time range including start and end time would be:

```
time_range=1449436224077:1449436235379
```

Time range without end time would imply that the current timestamp is the end time.

```
time_range=1449436224077:
```

All time ranges should contain the start time.

#### Time Interval Expression Syntax

Time intervals are expressed in the format of `\d+[Mwdhms]`.

For example, `1s` means 1 second, `2m` means 2 minutes, `12h` means 12 hours and `3d` means 3 days, `1w` means 1 week, and finally, 1M means 1 month.

#### Tagging Expression Syntax

Example:

```
tags=location:eq:china,reporter:ne:kenny
```

Multiple expressions are comma separated.

#### Supported Summary Type

avg, min, max, sum, last

#### Query for Field Value

This is used to query for a single value matching all the expressions, applied with summary_type.

Since the value is aggregated according to `summary_type`, the returned value won't have a timestamp attached to it.

**request**

```
GET /channels/<channel_id>/query?field=<field>&tags=<tagging expression>&filters=<filtering expression>&summary_type=<summary_type>&time_range=<time_range expression>
```

`field` and `summary_type` are required.

`tags`, `filters`, `time_range` are optional.

**example**

```
GET /channels/1/query?field=depth&tags=reporter:eq:yang&filters=depth:gt:4&summary_type=avg&time_range=1449436224077:
```

**response**

```
{ "value" : 12.5 }
```

For querying gauges,

```
GET /channels/1/query?field=depth&tags=reporter:eq:yang&summary_type=last
```
**response**

```
{ "value" : 17.6 }
```

###*Query for Time Serials*

This is used to query for a serial of timestamped values with applied summaries for each interval.

**request**

```
GET /channels/<channel_id>/serials?field=<field>&tags=<tagging expression>&filters=<filtering expression>&summary_type=<summary_type>&time_range=<time_range expression>&time_interval=<interval expression>
```

`field`, `time_range`, `time_interval`, `summary_type` are required.

`tags`, `filters` are optional.

**example**

```
GET /channels/1/serials?field=depth&tags=reporter:eq:yang&filters=depth:gt:15&summary_type=avg&time_range=1449436224077:1449436235379&time_interval=1s
```

**response**

```
[
  { "timestamp": 1449456213000, "value": null },
  { "timestamp": 1449456214000, "value": null },
  { "timestamp": 1449456215000, "value": 112 },
  { "timestamp": 1449456216000, "value": 109 },
  { "timestamp": 1449456217000, "value": null },
  { "timestamp": 1449456218000, "value": null },
  { "timestamp": 1449456219000, "value": null },
  { "timestamp": 1449456220000, "value": 155 },
  { "timestamp": 1449456221000, "value": 120 },
  { "timestamp": 1449456222000, "value": 173 }
]
```

The timestamp returned in response is always unix milliseconds from epoch.


###*Query for Raw Data*

This is usually for testing purposes.

**request**

```
GET /channels/<channel_id>/raw?fields=<fields>&tags=<tagging expression>&filters=<filtering expression>&time_range=<time_range expression>
```

`fields` and `time_range` are required.

`tags`, `filters`, `order`, `limit` and `offset` are optional.

`summary_type`, and `time_interval` are omitted.

`fields` can include multiple fields to be returned at a time, use `*` to return all fields.

**example**

```
GET /channels/1/raw?fields=depth,width&tags=reporter:eq:yang&filters=width:gt:4,width:le:10&time_range=1449436224077:1449436235379&order=desc&limit=3&offset=3
```

**response**

```
{
  "depth": [
    { "timestamp": 1449456219387, "value": 153 },
    { "timestamp": 1449456218385, "value": 143 },
    { "timestamp": 1449456217385, "value": 167 }
  ],
  "width": [
    { "timestamp": 1449456219387, "value": 10 },
    { "timestamp": 1449456218385, "value": 9 },
    { "timestamp": 1449456217385, "value": 4 }
  ]
}
```

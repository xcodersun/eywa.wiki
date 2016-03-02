Once your clients are generating data to Eywa, you should be able to query various data out of it.
This page describes the simple query interfaces to achieve that goal.

For better understanding, let's take a look some example data.

*Channel Definition*

```json
{
  "name": "water level",
  "fields": {
    "depth": "int",
    "width": "int"
  },
  "tags": ["location", "reporter", "weather"]
}
```

*Sample Data*

|timestamp|depth|location|reporter|weather|width|
|----|-----|--------|--------|-------|-----|
|1452296409000   |130 | us    |  kenny   | sunny    | 6   |
|1452296278000   |153 | china |  mike    | sunny    | 1   |
|1452296505000   |112 | china |  mike    | sunny    | 5   |
|1452297212000  |167 | us    |  kenny   | cloudy    | 4   |
|1452297385000  |109 | china |  kenny   | cloudy   | 8   |
|1452297679000  |143 | us    |  mike   | cloud    | 9   |
|1452298125000  |153 | us    |  mike    | sunny    | 10  |
|1452298259000  |155 | china |  kenny   | sunny    | 3   |
|1452298222000  |135 | us    |  mike    | sunny    | 3   |
|1452298646000  |120 | china |  kenny   | cloudy   | 0   |
|1452298866000  |null| china |  mike    | sunny    | 5   |

Basic Syntax
-----------------

#### Time Range Expression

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

#### Time Interval Expression

Time intervals are expressed in the format of `\d+[Mwdhms]`.

For example, `1s` means 1 second, `2m` means 2 minutes, `12h` means 12 hours and `3d` means 3 days, `1w` means 1 week, and finally, 1M means 1 month.

#### Tagging Expression

Example:

```
tags=location:eq:china,reporter:eq:kenny
```

Multiple expressions are comma separated.

#### Supported Summary Types

avg, min, max, sum, last


Query for Field Value
---------------------

This is used to query for a single value matching all the expressions, applied with summary_type.

Since the value is aggregated according to `summary_type`, the returned value won't have a timestamp attached to it.

**request**

```bash
GET /channels/<channel_id>/value?field=<field>&tags=<tagging expression>&summary_type=<summary_type>&time_range=<time_range expression>
```

`field`, `summary_type`, and `time_range` are required.

`tags` is optional.

**example**

```bash
GET /channels/1/value?field=depth&tags=reporter:eq:mike&summary_type=avg&time_range=1449436224077:
```

**response**

```json
{ "value" : 12.5 }
```

Specifically, for querying gauges,

```bash
GET /channels/1/value?field=depth&tags=reporter:eq:mike&summary_type=last
```
**response**

```json
{ "value" : 17.6 }
```

Query for Time Series
---------------------

This is used to query for a series of timestamped values with applied summaries in each interval.

**request**

```bash
GET /channels/<channel_id>/series?field=<field>&tags=<tagging expression>&summary_type=<summary_type>&time_range=<time_range expression>&time_interval=<interval expression>
```

`field`, `time_range`, `time_interval`, `summary_type` are required.

`tags` are optional.

**example**

```
GET /channels/1/series?field=depth&tags=reporter:eq:mike&summary_type=avg&time_range=1449436224077:1449436235379&time_interval=1s
```

**response**

```json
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

The timestamp returned in response is always unix milliseconds from epoch too.


Query for Raw Data
------------------

This is usually for testing purposes, or data exporting.

**request**

```
GET /channels/<channel_id>/raw?fields=<fields>&tags=<tagging expression>&time_range=<time_range expression>
```

`fields` and `time_range` are required.

`tags`, `order`, `limit` and `offset` are optional.

`summary_type`, and `time_interval` are omitted.

`fields` can include multiple fields to be returned at a time, use `*` to return all fields.

**example**

```
GET /channels/1/raw?fields=depth,width&tags=reporter:eq:mike&time_range=1449436224077:1449436235379&order=desc&limit=3&offset=3
```

**response**

```json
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

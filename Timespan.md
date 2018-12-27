<h2 id=overview>Overview</h2>

Structured field to create Timespan for Requests

## Fields

| Name | Type | Description |
| --- | --- | --- |
| days | Int | Days of the timespan (e.g. 1) |
| hours | Int | Hours of the timespan (e.g. 0-24) |
| minutes | Int | Minutes of the timespan (e.g. 0-60) |
| seconds | Int | Seconds of the timespan (e.g. 0-60) |

## Methods

#### 1. toString

##### Description:

Formats the Timespan object into a String that fits the Timespan syntax required by the TestRail API.

##### Returns:

String - <i>("1d4h26m3s")</i>

#### 2. parseTimespan

##### Description:

Parse a String value to create a Timespan object.

##### Returns:

[Timespan](#overview)

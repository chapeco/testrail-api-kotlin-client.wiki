<h2 id=overview>Overview</h2>

## Fields

| Name | Type | Description | Request Methods |
| --- | --- | --- | --- |
| configs | List<[Config](https://github.com/chapeco/testrail-api-kotlin-client/wiki/Config)\> | TODO | getResultFields |
| description | String | TODO | getResultFields |
| displayOrder | Int | TODO | getResultFields |
| id | Int | TODO | getResultFields |
| label | String | TODO | getResultFields |
| name | String | TODO | getResultFields |
| systemName | String | TODO | getResultFields |
| typeId | Int | TODO | getResultFields |
| isActive | Boolean | TODO | getResultFields |
| includeAll | Boolean | TODO | getResultFields |
| templateIds | List<Int\> | TODO | getResultFields |

## Methods

### GET Requests:

---

#### 1. getResultFields

##### Description:

Returns a list of available test result custom fields.

##### Returns:

- List<[ResultField](#overview)\>

##### Example:

```
val someResultFieldsList = ResultField().getResultFields()
```

&nbsp;
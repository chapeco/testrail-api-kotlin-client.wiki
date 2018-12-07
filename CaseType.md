<h2 id=overview>Overview</h2>

Category used to identify and describe the purpose of a particular test case 

## Fields

| Name | Type | Description | Request Methods |
| --- | --- | --- | --- |
| id | Int | The unique ID of the case type | getCaseTypes |
| isDefault | Boolean | The is_default field is true for the default case type and false otherwise. | getCaseTypes |
| name | String | Name of the case type | getCaseTypes |

## Methods

### GET Requests:

---

#### 1. getCaseTypes

##### Description:

Returns a list of available case types.

##### Returns:

- [List<CaseType\>](#overview)

##### Example:

```
val caseTypesList = CaseType().getCaseTypes()
```

&nbsp;
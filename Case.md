<h2 id=overview>Overview</h2>

A test case in TestRail consists of a description of the test's prerequisites, a list of test steps and the expected result. A test case can ideally be verified by a single tester in a short period of time and confirms a specific functionality, documents a task or verifies a project artifact. <sub>[Source](http://docs.gurock.com/testrail-userguide/userguide-gettingstarted)</sub>

## Fields

| Name | Type | Description | Request Methods
| --- | --- | --- | --- |
| createdBy | Int | TODO | TODO |
| createdOn | Timestamp | TODO | TODO |
| estimateForecast | Timespan | TODO | TODO |
| id | Int | TODO | TODO |
| sectionId | Int | TODO | TODO |
| suiteId | Int | TODO | TODO |
| updatedBy | Int | TODO | TODO |
| updatedOn | Timestamp | TODO | TODO |
| title | String | TODO | TODO |
| templateId | Int | TODO | TODO |
| typeId | Int | TODO | TODO |
| priorityId | Int | TODO | TODO |
| estimate | Timespan | TODO | TODO |
| milestoneId | Int | TODO | TODO |
| refs | String | TODO | TODO |
| automationType | String | TODO | TODO |
| expected | String | TODO | TODO |
| preconds | String | TODO | TODO |
| steps | String | TODO | TODO |
| stepsSeparated | String | TODO | TODO |
| mission | String | TODO | TODO |
| goals | String | TODO | TODO |

## Methods

### GET Requests:

---

#### 1. getCase

##### Description:

Returns an existing test case.

##### Parameters:

| Name | Type | Description | Required |
| --- | ---|  --- | --- |
| caseId | Int | TODO | Yes |

##### Returns:

- [Case](#overview)

##### Example:

```
val caseId = 1
val caseObject = Case().getCase(caseId)
```

&nbsp;

#### 2. getCases

##### Description:

Returns a list of test cases for a test suite or specific section in a test suite.

##### Parameters:

| Name | Type | Description | Required |
| --- | ---|  --- | --- |
| projectId | Int | TODO | Yes |
| suiteId | Int | TODO | Yes (Optional if the project is operating in single suite mode) |
| sectionId | Int | TODO | No |
| createdAfter | Timestamp | TODO | No |
| createdBefore | Timestamp | TODO | No |
| createdBy | List\<Int\> | TODO | No |
| milestoneId | List\<Int\> | TODO | No |
| priorityId | List\<Int\> | TODO | No |
| templateId | List\<Int\> | TODO | No |
| typeId | List\<Int\> | TODO | No |
| updatedAfter | Timestamp | TODO | No |
| updatedBefore | Timestamp | TODO | No |
| updatedBy | List\<Int\> | TODO | No |

##### Returns:

- [Case](#overview)

##### Example:

```
val projectId = 1
val caseObject = Case().getCases(projectId)
```

&nbsp;

### POST Requests:

---

#### - addCase

#### - updateCase

#### - deleteCase


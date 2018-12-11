<h2 id=overview>Overview</h2>

## Fields

| Name | Type | Description | Request Methods |
| --- | --- | --- | --- |
| completedOn | Timestamp | The date/time when the test suite was closed (as UNIX timestamp) (added with TestRail 4.0) | TODO |
| id | Int | The unique ID of the test suite | TODO |
| isBaseline | Boolean | True if the test suite is a baseline test suite and false otherwise (added with TestRail 4.0) | TODO |
| isCompleted | Boolean | True if the test suite is marked as completed/archived and false otherwise (added with TestRail 4.0) | TODO |
| isMaster | Boolean | True if the test suite is a master test suite and false otherwise (added with TestRail 4.0) | TODO |
| projectId | Int | The ID of the project this test suite belongs to | TODO |
| url | String | The ID of the project this test suite belongs to | TODO |
| name | String | The name of the test suite | TODO |
| description | String | The description of the test suite | TODO |

## Methods

### GET Requests:

---

#### 1. getSuite

##### Description:

Returns an existing test suite.

##### Parameters:

| Name | Type | Description | Required |
| --- | ---|  --- | --- |
| suiteId | Int | The ID of the test suite | Yes |

##### Returns:

- []()

##### Example:

```

```

&nbsp;

#### 2. getSuites

##### Description:

Returns a list of test suites for a project.

##### Parameters:

| Name | Type | Description | Required |
| --- | ---|  --- | --- |
| projectId | Int | The ID of the project | Yes |

##### Returns:

- []()

##### Example:

```

```

&nbsp;

### POST Requests:

---

#### 1. addSuite

##### Description:

Creates a new test suite.

##### Required Parameters:

- [projectId](#projectid)

##### Returns:

[]()

##### Example:

```

```

&nbsp;

#### 2. updateSuite

##### Description:

Updates an existing test suite (partial updates are supported, i.e. you can submit and update specific fields only).

##### Required Parameters:

- [suiteId](#suiteid)

##### Returns:

[]()

##### Example:

```

```

&nbsp;

#### 3. deleteSuite

##### Description:

Deletes an existing test suite.

##### Required Parameters:

- [suiteId](#suiteid)

##### Returns:

[]()

##### Example:

```

```

&nbsp;
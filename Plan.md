<h2 id=overview>Overview</h2>

A test plan allows you to start multiple test runs at once, either if you have many test suites or if you want to test against multiple configurations (where a configuration can be anything you need to test your project against, such as different operating systems or web browsers).

## Fields

| Name | Type | Description | Request Methods |
| --- | --- | --- | --- |
| assignedToId | Int | The ID of the user the entire test plan is assigned to | getPlan, getPlans |
| blockedCount | Int | The amount of tests in the test plan marked as blocked | getPlan, getPlans |
| completedOn | <a href='https://github.com/chapeco/testrail-api-kotlin-client/wiki/Timestamp'>Timestamp</a> | The date/time when the test plan was closed (as UNIX timestamp) | getPlan, getPlans |
| createdBy | Int | The ID of the user who created the test plan | getPlan, getPlans |
| createdOn | <a href='https://github.com/chapeco/testrail-api-kotlin-client/wiki/Timestamp'>Timestamp</a> | The date/time when the test plan was created (as UNIX timestamp)| getPlan, getPlans |
| customStatusCount1 | Int | The amount of tests in the test plan with the respective custom status | getPlan, getPlans |
| customStatusCount2 | Int | The amount of tests in the test plan with the respective custom status | getPlan, getPlans |
| customStatusCount3 | Int | The amount of tests in the test plan with the respective custom status | getPlan, getPlans |
| customStatusCount4 | Int | The amount of tests in the test plan with the respective custom status | getPlan, getPlans |
| customStatusCount5 | Int | The amount of tests in the test plan with the respective custom status | getPlan, getPlans |
| customStatusCount6 | Int | The amount of tests in the test plan with the respective custom status | getPlan, getPlans |
| customStatusCount7 | Int | The amount of tests in the test plan with the respective custom status | getPlan, getPlans |
| id | Int | The unique ID of the test plan | getPlan, getPlans, updatePlan, closePlan, deletePlan |
| failedCount | Int | The amount of tests in the test plan marked as failed | getPlan, getPlans |
| isCompleted | Boolean | True if the test plan was closed and false otherwise | getPlan, getPlans |
| passedCount | Int | The amount of tests in the test plan marked as passed | getPlan, getPlans |
| projectId | Int | The ID of the project this test plan belongs to | getPlan, getPlans, addPlan, updatePlan |
| retestCount | Int | The amount of tests in the test plan marked as retest | getPlan, getPlans |
| untestedCount | Int | The amount of tests in the test plan marked as untested | getPlan, getPlans |
| url | String | The address/URL of the test plan in the user interface | getPlan, getPlans |
| name | String | The name of the test plan | getPlan, getPlans, addPlan, updatePlan |
| description | String | The description of the test plan | getPlan, getPlans, addPlan, updatePlan |
| milestoneId | Int | The ID of the milestone this test plan belongs to | getPlan, getPlans, addPlan, updatePlan |
| entries | List<[PlanEntry](https://github.com/chapeco/testrail-api-kotlin-client/wiki/PlanEntry)\> | An array of 'entries', i.e. group of test runs | getPlan, addPlan |

## Methods

### GET Requests:

---

#### 1. getPlan

##### Description:

Returns an existing test plan.

##### Parameters:

| Name | Type | Description | Required |
| --- | ---|  --- | --- |
| planId | Int | The ID of the test plan | Yes |

##### Returns:

- [Plan](#overview)

##### Example:

```
val somePlan = Plan().getPlan(planId = 1)
```

&nbsp;

#### 2. getPlans

##### Description:

Returns a list of test plans for a project.

##### Parameters:

| Name | Type | Description | Required |
| --- | ---|  --- | --- |
| projectId | Int | The ID of the project | Yes |
| createdAfter | <a href='https://github.com/chapeco/testrail-api-kotlin-client/wiki/Timestamp'>Timestamp</a> | Only return test plans created after this date (as UNIX timestamp). | No |
| createdBefore | <a href='https://github.com/chapeco/testrail-api-kotlin-client/wiki/Timestamp'>Timestamp</a> | Only return test plans created before this date (as UNIX timestamp). | No |
| createdBy | List<Int\> | A comma-separated list of creators (user IDs) to filter by. | No |
| isCompleted | Boolean | True to return completed test plans only. False to return active test plans only. | No |
| limit | Int | Limit the result to :limit test plans. | No |
| offset | Int | Use :offset to skip records. | No |
| milestoneId | List<Int\> | A comma-separated list of milestone IDs to filter by. | No |

##### Returns:

- List<<a href='#overview'>Plan</a>\>

##### Example:

```
val somePlansList = Plan().getPlans(projectId = 1)
```

&nbsp;

### POST Requests:

---

#### 1. addPlan

##### Description:

Creates a new test plan.

##### Required Parameters:

- [projectId](#projectid)
- [name](#name)

##### Returns:

- [Plan](#overview)

##### Example:

```
val somePlan = Plan(
    projectId = 1,
    name = "Some Plan Name"
)
somePlan.addPlan()
```

&nbsp;

#### 2. updatePlan

##### Description:

Updates an existing test plan (partial updates are supported, i.e. you can submit and update specific fields only).

##### Required Parameters:

- [planId](#id)

##### Returns:

- [Plan](#overview)

##### Example:

```
val somePlan = Plan(
    id = 1,
    name = "Some Updated Plan Name"
)
somePlan.updatePlan()
```

&nbsp;

#### 3. closePlan

##### Description:

Closes an existing test plan and archives its test runs & results.

##### Required Parameters:

- [planId](#id)

##### Returns:

- [Plan](#overview)

##### Example:

```
val somePlan = Plan(id = 1)
somePlan.closePlan()
```

&nbsp;

#### 4. deletePlan

##### Description:

Deletes an existing test plan.

##### Required Parameters:

- [planId](#id)

##### Example:

```
val somePlan = Plan(id = 1)
somePlan.deletePlan()
```

&nbsp;
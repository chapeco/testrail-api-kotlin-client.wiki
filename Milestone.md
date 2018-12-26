<h2 id=overview>Overview</h2>

Milestones are associated with project and one of the best ways to track the progress and timeline. It is similar to the small targets in a project. A milestone can be an important target such as a planned public software release, an internal test version, a new beta release for an important customer etc.

Once stakeholders add milestones to TestRail, users can assign test runs to specific milestones. It helps to track the milestone’s test results and progress separately. Especially if multiple milestones are in progress in parallel or if users have many test runs active at the same time.

## Fields

| Name | Type | Description | Request Methods |
| --- | --- | --- | --- |
| completedOn | <a href='https://github.com/chapeco/testrail-api-kotlin-client/wiki/Timestamp'>Timestamp</a> | The date/time when the milestone was marked as completed (as UNIX timestamp) | getMilestone, getMilestones |
| id | Int | The unique ID of the milestone | getMilestone, getMilestones, updateMilestone, deleteMilestone |
| milestones | List<[Milestone](#overview)\> | The sub milestones that belong to the milestone (if any); only available with get_milestone (available since TestRail 5.3) | getMilestone, getMilestones |
| projectId | Int | The ID of the project the milestone belongs to | getMilestone, getMilestones, addMilestone |
| startedOn | <a href='https://github.com/chapeco/testrail-api-kotlin-client/wiki/Timestamp'>Timestamp</a> | The date/time when the milestone was started (as UNIX timestamp) (available since TestRail 5.3) | getMilestone, getMilestones |
| url | String | The address/URL of the milestone in the user interface | getMilestone, getMilestones |
| name | String | The name of the milestone | getMilestone, getMilestones, addMilestone |
| description | String | The description of the milestone | getMilestone, getMilestones, addMilestone |
| dueOn | <a href='https://github.com/chapeco/testrail-api-kotlin-client/wiki/Timestamp'>Timestamp</a> | The due date/time of the milestone (as UNIX timestamp) | getMilestone, getMilestones, addMilestone |
| parentId | Int | The ID of the parent milestone the milestone belongs to (if any) (available since TestRail 5.3) | getMilestone, getMilestones, addMilestone, updateMilestone |
| startOn | <a href='https://github.com/chapeco/testrail-api-kotlin-client/wiki/Timestamp'>Timestamp</a> | The scheduled start date/time of the milestone (as UNIX timestamp) (available since TestRail 5.3) | getMilestone, getMilestones, addMilestone, updateMilestone |
| isCompleted | Boolean | True if the milestone is marked as completed and false otherwise | getMilestone, getMilestones, updateMilestone |
| isStarted | Boolean | True if the milestone is marked as started and false otherwise (available since TestRail 5.3) | getMilestone, getMilestones, updateMilestone |

## Methods

### GET Requests:

---

#### 1. getMilestone

##### Description:

Returns an existing milestone.

##### Parameters:

| Name | Type | Description | Required |
| --- | ---|  --- | --- |
| milestoneId | Int | The unique ID of the milestone | Yes |

##### Returns:

- [Milestone](#overview)

##### Example:

```
val someMilestone = Milestone().getMilestone(milestoneId = 1)
```

&nbsp;

#### 2. getMilestones

##### Description:

Returns the list of milestones for a project.

##### Parameters:

| Name | Type | Description | Required |
| --- | ---|  --- | --- |
| projectId | Int | The ID of the project the milestone belongs to | Yes |
| isCompleted | Boolean | True to return completed milestones only. False to return open (active/upcoming) milestones only (available since TestRail 4.0). | No |
| isStarted | Boolean | True to return started milestones only. False to return upcoming milestones only (available since TestRail 5.3). | No |

##### Returns:

- List<<a href='#overview'>Milestone</a>\>

##### Example:

```
val someMilestonesList = Milestone().getMilestones(projectId = 1)
```

&nbsp;

### POST Requests:

---

#### 1. addMilestone

##### Description:

Creates a new milestone.

##### Required Parameters:

- [projectId](#projectid)
- [name](#name)

##### Returns:

- [Milestone](#overview)

##### Example:

```
val someMilestone = Milestone(
    projectId = 1,
    name = "Some Milestone Name"
)
someMilestone.addMilestone()
```

&nbsp;

#### 2. updateMilestone

##### Description:

Updates an existing milestone (partial updates are supported, i.e. you can submit and update specific fields only).

##### Required Parameters:

- [milestoneId](#id)

##### Returns:

- [Milestone](#overview)

##### Example:

```
val someMilestone = Milestone(
    id = 1,
    name = "Some Updated Milestone Name"
)
someMilestone.updateMilestone()
```

&nbsp;

#### 3. deleteMilestone

##### Description:

Deletes an existing milestone.

##### Required Parameters:

- [milestoneId](#id)

##### Example:

```
val someMilestone = Milestone(
    id = 1
)
someMilestone.deleteMilestone()
```

&nbsp;
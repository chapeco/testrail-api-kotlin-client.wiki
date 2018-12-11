<h2 id=overview>Overview</h2>

TODO

## Fields

| Name | Type | Description | Request Methods |
| --- | --- | --- | --- |
| email | String | The email address of the user as configured in TestRail | TODO |
| id | Int | The unique ID of the user | TODO |
| isActive | Boolean | True if the user is active and false otherwise | TODO |
| name | String | The full name of the user | TODO |

## Methods

### GET Requests:

---

#### 1. getUser

##### Description:

Returns an existing user.

##### Parameters:

| Name | Type | Description | Required |
| --- | ---|  --- | --- |
| userId | Int | The ID of the user | Yes |

##### Returns:

- []()

##### Example:

```

```

&nbsp;

#### 2. getUserByEmail

##### Description:

Returns an existing user by his/her email address.

##### Parameters:

| Name | Type | Description | Required |
| --- | ---|  --- | --- |
| email | String | The email address to get the user for | Yes |

##### Returns:

- []()

##### Example:

```

```

&nbsp;

#### 3. getUsers

##### Description:

Returns a list of users.

##### Returns:

- []()

##### Example:

```

```

&nbsp;
<h2 id=overview>Overview</h2>

A custom field can have different configurations and options per project which is indicated by the configs field. To check if a custom field is applicable to a specific project (and to find out the field options for this project), the context of the field configuration must either be global (is_global) or include the ID of the project in project_ids.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| context | <a href="https://github.com/chapeco/testrail-api-kotlin-client/wiki/Context">Context</a> | The context of the field configuration must either be global (is_global) or include the ID of the project in project_ids |
| options | <a href="https://github.com/chapeco/testrail-api-kotlin-client/wiki/Options">Options</a> | Options for custom field |
| id | String | The unique ID of the Case Field |

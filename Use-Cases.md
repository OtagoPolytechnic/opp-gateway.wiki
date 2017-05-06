# Create Use Cases here for planning API Routes

## Student
|CRUD|Description |Required info |API route |Conditions |
|----|------------|--------------|----------|-----------|
|Retrieve|Student wishes to view all of their checkpoints for a given paper|user_id, paper_id|GET /checkpoints/paper/{paper_id}|Student is actually enrolled in that paper|
|Retrieve|Student wishes to see all papers they are enrolled in|user_id|GET /papers|None|

## Lecturer
### Gradebooks
#### Condition on user being a lecturer
|CRUD|Description |Required info |API route |Conditions |
|----|------------|--------------|----------|-----------|
|Create|Create a gradebook for a given paperInstance|user_id,paperinstance_id|POST /gradebooks/|Gradebook doesn't already exist|
|Retrieve|Get list of gradebooks for a given lecturer|user_id|GET /gradebooks|None|
|Retrieve|Get a particular gradebook|gradebook_id|Get /gradebooks/{gradebook_id}|User has access to that gradebook|
|Update|No details in a gradebook to change|None|None|None|
|Delete|Remove a particular gradebook|gradebook_id|DELETE /gradebook|Only included for completeness

### Checkpoints
|CRUD|Description |Required info |API route |Conditions |
|----|------------|--------------|----------|-----------|
|Create|Create a new checkpoint|gradebook_id, weight, date|/POST /checkpoints|None|
|Create|Give a student a mark in a particular checkpoint|checkpoint_id, user_id,score|/POST checkpoints/{checkpoint_id}|User is in the checkpoints paper|
|Update|Change a students mark|checkpoint_id, user_id, score|/PATCH /checkpoint/{checkpoint_id}/|Student already had a mark|
|Delete|Remove a students mark|checkpoint_id, user_id|/DELETE /checkpoint|Student had a mark already|
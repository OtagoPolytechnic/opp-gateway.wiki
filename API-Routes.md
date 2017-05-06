# API Routes

## Gradebooks
|Done|CRUD    |Description     |Required info     |API route     |Returns     |Conditions/notes     |
|----|--------|----------------|------------------|--------------|------------|---------------------|
|Yes |Create  |Create new gradebook|paper_instance_id|POST /gradebooks/|Returns 400 if gradebook already exists, otherwise new gradebook||
|No  |Retrieve|Get gradebook by gradebook id|gradebook_id|GET /gradebooks/{gradebook}|Returns gradebook if it exists, 404 exception is not caught(Laravel error)||
|Yes |Update  |||||Never used|
|Yes |Delete  |||||Never used|

## Checkpoints
|Done|CRUD    |Description     |Required info     |API route     |Returns     |Conditions/notes     |
|----|--------|----------------|------------------|--------------|------------|---------------------|
|Yes |Create  |Create checkpoint for a gradebook|name, weight, total, date and gradebook_id|POST /gradebooks/{gradebook}/checkpoints|New checkpoint|None|
|Yes |Retrieve|Get all checkpoints for a given gradebook|gradebook_id|GET /gradebooks/{gradebook}/checkpoints|All checkpoints|None|
|No  |Update  |Edit values of an existing checkpoint|checkpoint_id and at least one of name, weight, total, date|PATCH /checkpoints/{checkpoint}|200 for success, 400 for invalid data, 404 if checkpoint doesn't exist||


## Checkpoint_user (student scores)
|Done|CRUD    |Description     |Required info     |API route     |Returns     |Conditions/notes     |
|----|--------|----------------|------------------|--------------|------------|---------------------|
|Yes |Create  |Assign a score to a checkpoint for a user|Checkpoint, score and user_id|POST /scores/{checkpoint}|400 If already exists, 201 if successful||
|Yes |Delete |Delete a score for a user in a given checkpoint|Checkpoint and user_id|DELETE /scores/{checkpoint}|404 if score doesn't not exist already||
|Yes |Update  |Change an existing student score|Checkpoint, user_id and new score|PATCH /scores/{checkpoint}|404 if checkpoint_user doesn't exist(score for that user), 200 if successful|Laravel captures error for invalid checkpoint|


## Paperinstances
|Done|CRUD    |Description     |Required info     |API route     |Returns     |Conditions/notes     |
|----|--------|----------------|------------------|--------------|------------|---------------------|
|Yes |Retrieve|Get all students in a paperInstance|PaperInstance|paper-instances/{paperInstance}/students|List of students|Does not check that there is any student groups, just returns null list if that is the case|
|Yes |Retrieve|Get all lecturers for a given paperInstance|PaperInstance|paper-instances/{paperInstance}/lecturers|List of lecturers|Lecturer group must exist(database constraints) so no check to see if it is there|
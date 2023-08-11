### users table

| Fields          | Type    | Details                                          |
|-----------------|---------|--------------------------------------------------|
| id              | bigint  | not null, primary key, unique                    |
| first_name      | string  | not null                                         |
| last_name       | string  | not null                                         |
| candidate_id    | bigint  | not null, recruiting system                      |
| jobcode_id      | bigint  | not null, foreign key (jobs_table)               |
| level_id        | bigint  | not null, foreign key (levels_table)             |
| Mgr_id          | bigint  | not null, foreign key (users_table)              |
| start_date      | date    | not null                                         |
| termination_date| date    | not null                                         |
| position_id     | bigint  | not null, foreign key (org_table)                |
| company_id      | bigint  | not null, foreign key (company_table)            |

### users_effectiveDate_table

| Fields        | Type    | Details                                               |
|---------------|---------|--------------------------------------------------------|
| id            | bigint  | not null, primary key, unique                          |
| user_id       | bigint  | not null, foreign key (users_table), affected user     |
| field_name    | string  | not null, name of the field that changed               |
| old_value     | text    | previous value of the field, stored as text            |
| new_value     | text    | new value of the field, stored as text                 |
| effective_date| date    | not null, date when the change became effective        |

- `user_id` identifies the user affected by the change.
- `field_name` specifies which field in the `users` table was changed (e.g., "first_name").
- `old_value` and `new_value` store the previous and new values of the field as text, regardless of the original data type.
- `effective_date` records the date when the change became effective.

### jobs_table 

| Fields                      | Type    | Details                      |
|-----------------------------|---------|-------------------------------|
| id                          | bigint  | not null, primary key, unique |
| job_code                    | string  | not null, unique              |
| job_code_description        | string  | not null                      |
| job_function_code           | string  | not null                      |
| job_function_code_description| string | not null                      |

### level_table

| Fields           | Type    | Details                      |
|------------------|---------|-------------------------------|
| id               | bigint  | not null, primary key, unique |
| level_code       | string  | not null, unique              |
| level_description| string  | not null                      |

### Organization_hierarchy_table 

| Fields                | Type    | Details                     |
|-----------------------|---------|------------------------------|
| id                    | bigint  | not null, primary, unique    |
| position_code         | string  | not null, unique             |
| position_description  | string  | not null                     |
| mgr_position_code     | string  | not null                     |
| org_level_one_id      | string  | not null                     |
| org_level_one_name    | string  | not null                     |
| org_level_two_id      | string  | not null                     |
| org_level_two_name    | string  | not null                     |
| org_level_three_id    | string  | not null                     |
| org_level_three_name  | string  | not null                     |

### case_request_table 

| Fields          | Type    | Details                              |
|-----------------|---------|---------------------------------------|
| id              | bigint  | not null, primary, unique             |
| request_title   | string  | not null                              |
| request_category| string  | not null, drop-down selection         |
| requester_id    | bigint  | not null, unique                      |
| request         | text    | not null, maximum 800 characters      |
| request_date    | date    | not null                              |

### case_comments_table 

| Fields                 | Type    | Details                                      |
|------------------------|---------|-----------------------------------------------|
| id                     | bigint  | not null, primary, unique                     |
| case_id                | bigint  | not null, foreign key (case_request_table)    |
| receiver_1_id          | bigint  | not null, unique                              |
| receiver_1_comments    | string  | not null                                      |
| receiver_1_comment_date| date    | not null                                      |
| receiver_2_id          | bigint  | not null                                      |
| receiver_2_comments    | string  | not null                                      |
| receiver_2_comment_date| date    | not null                                      |

### company_table 

| Fields       | Type    | Details                      |
|--------------|---------|-------------------------------|
| id           | bigint  | not null, primary, unique     |
| company_id   | bigint  | not null, indexed, unique     |
| company_name | text    | not null                      |


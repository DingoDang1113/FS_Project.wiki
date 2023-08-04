## The website is operating with following data tables
+ users table

|Fields |Type |Details |
|---|---|---|
| id | bignit | not null, primary key, unique |
| first_name | string | not null |
| last_name | string | not null |
| candidate_id | bignit | not null |
| gender | string | not null |
| birth_date | date | not null |
| ethnicity | string | not null |
| jobcode_id | bignit | not null, foreign_key |
| level_id | bignit | not null, foreign_key |
| office_id | bignit | not null, foreign_key |
| Mgr_id | bignit | not null, foreign_key |
| start_date | date | not null, foreign_key |
| salary | integer | not null |
| dept_id | bignit | not null, foreign_key |
| position_id | bignit | not null, foreign_key |

+ jobs_table 

|Fields |Type |Details |
|---|---|---|
| id | bignit | not null, primary key, unique |
| job_code | string | not null, unique |
| job_code_description | string | not null |
| job_family_code | string | not null |
| job_family_description | string | not null |
| job_function_code | string | not null |
| job_function_code_description | string | not null |


+ level_table

|Fields |Type |Details |
|---|---|---|
| id | bignit | not null, primary key, unique |
| level_code | string | not null, unique |
| level_description | string | not null |
| title | string | optional |


+ Organization_hierachy_table 

| Fields | Type | Description |
|---|---|---|
| id | bignit | not null, primary, unique |
| position_code | string | not null, unique |
| position_description | string | not null |
| mgr_position_code | string | not null |
| matrix_mgr_position_code | string | optional |
| department_code | string | not null |
| department_description | string | not null |
| org_level_one_id | string | not null |
| org_level_one_name | string | not null |
| org_level_two_id | string | not null |
| org_level-two_name | string | not null |
| org_level_three_id | string | not null |
| org_level_three_name | string | not null |

+ case_table 

| Fields | Type | Description |
|---|---|---|
| id | bignit | not null, primary, unique |
| request_title | string | not null |
| request_category | string | not null, drop-down selection |
| requester_id | bignit | not null, unique |
| request | text | not null, maximum 800 |
| requeste_date | date | not null |
| receiver_Lv1_id | bignit | not null, unique |
| receiver_Lv1_comments | string | not null |
| receiver_Lvl1_comment_date | date | not null |
| receiver_Lv2_id | bignit | not null |
| receiver_Lv2_comments | string | not null |
| receiver_Lvl2_comment_date | date | not null |
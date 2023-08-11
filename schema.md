## The website is operating with following data tables
+ users table

|Fields |Type |Details |
|---|---|---|
| id | bignit | not null, primary key, unique |
| first_name | string | not null |
| last_name | string | not null |
| candidate_id | bignit | not null, (recruiting system) |
| jobcode_id | bignit | not null, foreign_key, jobs_table|
| level_id | bignit | not null, foreign_key, levels_table|
| Mgr_id | bignit | not null, foreign_key, users_table |
| start_date | date | not null |
| termination_date | date | not null |
| position_id | bignit | not null, foreign_key, org_table |
| company_id | bignit | not null, foreign_key, company_table |


+ jobs_table 

|Fields |Type |Details |
|---|---|---|
| id | bignit | not null, primary key, unique |
| job_code | string | not null, unique |
| job_code_description | string | not null |
| job_function_code | string | not null |
| job_function_code_description | string | not null |


+ level_table

|Fields |Type |Details |
|---|---|---|
| id | bignit | not null, primary key, unique |
| level_code | string | not null, unique |
| level_description | string | not null |


+ Organization_hierachy_table 

| Fields | Type | Description |
|---|---|---|
| id | bignit | not null, primary, unique |
| position_code | string | not null, unique |
| position_description | string | not null |
| mgr_position_code | string | not null |
| org_level_one_id | string | not null |
| org_level_one_name | string | not null |
| org_level_two_id | string | not null |
| org_level-two_name | string | not null |
| org_level_three_id | string | not null |
| org_level_three_name | string | not null |

+ case_request_table 

| Fields | Type | Description |
|---|---|---|
| id | bignit | not null, primary, unique |
| request_title | string | not null |
| request_category | string | not null, drop-down selection |
| requester_id | bignit | not null, unique |
| request | text | not null, maximum 800 |
| request_date | date | not null |

+ case_comments_table 

| Fields | Type | Description |
| id | bignit | not null, primary, unique |
| case_id | bignit | not null, foreign_key, case_request_table|
| receiver_1_id | bignit | not null, unique |
| receiver_1_comments | string | not null |
| receiver_1_comment_date | date | not null |
| receiver_2_id | bignit | not null |
| receiver_2_comments | string | not null |
| receiver_2_comment_date | date | not null |

+ company_table 

| Fields | Type | Description |
| id | bignit | not null, primary, unique |
| comapany_id | bignit | not null, indexed, unique |
| comapany_name | text| not null |

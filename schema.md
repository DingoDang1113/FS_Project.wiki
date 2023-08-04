## The website is operating with following data tables
+ users 

| Fields | Type | Details |  |  |
|---|---|---|---|---|
| id | bignit | not null, primary key, unique |  |  |
| first_name | string | not null |  |  |
| last_name | string | not null |  |  |
| gender | string | not null |  |  |
| birth_date | date | not null |  |  |
| ethnicity | string | not null |  |  |
| jobcode_id | bignit | not null, foreign_key |  |  |
| level_id | bignit | not null, foreign_key |  |  |
| office_id | bignit | not null, foreign_key |  |  |
| Mgr_id | bignit | not null, foreign_key |  |  |
| start-date | date | not null, foreign_key |  |  |
| salary | integer | not null, foreign_key |  |  |

+ 
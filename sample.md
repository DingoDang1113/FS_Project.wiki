User Info Sample

``` js
[
  {
    "id": 101,
    "first_name": "John",
    "last_name": "Doe",
    "candidate_id": 10001,
    "gender": "M",
    "birth_date": "1992-02-10",
    "ethnicity": "Hispanic",
    "jobcode_id": 201,
    "level_id": 301,
    "office_id": 401,
    "Mgr_id": 501,
    "start_date": "2020-01-01",
    "salary": 60000,
    "dept_id": 601,
    "position_id": 701
  },
  {
    "id": 102,
    "first_name": "Jane",
    "last_name": "Smith",
    "candidate_id": 10002,
    "gender": "F",
    "birth_date": "1990-05-15",
    "ethnicity": "Caucasian",
    "jobcode_id": 202,
    "level_id": 302,
    "office_id": 402,
    "Mgr_id": 502,
    "start_date": "2019-06-01",
    "salary": 70000,
    "dept_id": 602,
    "position_id": 702
  }
]
```

Job Info Sample 

``` js 
[
  {
    "id": 201,
    "job_code": "JC101",
    "job_code_description": "Software Engineer",
    "job_family_code": "JFC001",
    "job_family_description": "Engineering",
    "job_function_code": "JFC001",
    "job_function_code_description": "Engineering"
  },
  {
    "id": 202,
    "job_code": "JC102",
    "job_code_description": "Data Scientist",
    "job_family_code": "JFC002",
    "job_family_description": "Data Science",
    "job_function_code": "JFC002",
    "job_function_code_description": "Analysis"
  }
]
```

Level Sample 

``` js 
[
  {
    "id": 301,
    "level_code": "LC101",
    "level_description": "Entry Level",
    "title": "Associate"
  },
  {
    "id": 302,
    "level_code": "LC102",
    "level_description": "Mid Level",
    "title": "Specialist"
  }
]
```

Hierarchy Sample 
``` js 
[
  {
    "id": 701,
    "position_code": "PC101",
    "position_description": "Software Dept",
    "mgr_position_code": "MPC001",
    "matrix_mgr_position_code": "MMC001",
    "department_code": "DC101",
    "department_description": "Software Engineering",
    "org_level_one_id": "OLO001",
    "org_level_one_name": "Technology",
    "org_level_two_id": "OLT001",
    "org_level_two_name": "Engineering",
    "org_level_three_id": "OLT003",
    "org_level_three_name": "Software"
  },
  {
    "id": 702,
    "position_code": "PC102",
    "position_description": "Data Science Dept",
    "mgr_position_code": "MPC002",
    "matrix_mgr_position_code": "MMC002",
    "department_code": "DC102",
    "department_description": "Data Analysis",
    "org_level_one_id": "OLO002",
    "org_level_one_name": "Technology",
    "org_level_two_id": "OLT002",
    "org_level_two_name": "Analysis",
    "org_level_three_id": "OLT004",
    "org_level_three_name": "Data Science"
  }
]
```
HR Case Sample 

``` js
[
  {
    "id": 901,
    "request_title": "Leave Request",
    "request_category": "HR Services",
    "requester_id": 101,
    "request": "I would like to request a leave of absence for personal reasons, starting next week.",
    "request_date": "2023-08-05",
    "receiver_Lv1_id": 1111,
    "receiver_Lv1_comments": "Leave request accepted. Coordinate with your manager for coverage.",
    "receiver_Lvl1_comment_date": "2023-08-05",
    "receiver_Lv2_id": 2222,
    "receiver_Lv2_comments": "Acknowledged. Make sure to update your calendar.",
    "receiver_Lvl2_comment_date": "2023-08-06"
  },
  {
    "id": 902,
    "request_title": "Salary Query",
    "request_category": "HR Services",
    "requester_id": 102,
    "request": "I have a question about my recent salary slip, there's an unclear deduction.",
    "request_date": "2023-08-05",
    "receiver_Lv1_id": 1112,
    "receiver_Lv1_comments": "Query acknowledged. Passing on to payroll department for clarification.",
    "receiver_Lvl1_comment_date": "2023-08-05",
    "receiver_Lv2_id": 2223,
    "receiver_Lv2_comments": "The deduction was for your health insurance premium. Let us know if you need more details.",
    "receiver_Lvl2_comment_date": "2023-08-06"
  }
]
```

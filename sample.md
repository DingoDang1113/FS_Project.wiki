``` js 

{
  "entities": {
    "users": {
      "101": {
        "id": 101,
        "first_name": "John",
        "last_name": "Doe",
        "candidate_id": 10001,
        "jobcode_id": "IT001",
        "level_id": 101,
        "Mgr_id": 301,
        "start_date": "2020-01-01",
        "termination_date": null,
        "position_id": "IT012345",
        "company_id": 01242
      },
      "102": {
        "id": 102
      }
    },
    "jobs_table": {
      "201": {
        "id": 201,
        "job_code": "IT001",
        "job_code_description": "Junior Software Developer",
        "job_function_code": "TECH",
        "job_function_code_description": "Technology"
      },
      "202": {}
    },
    "level_table": {
      "301": {
        "id": 301,
        "level_code": "101",
        "level_description": "junior"
      },
      "302": {}
    },
    "Organization_hierarchy_table": {
      "701": {
        "id": 701,
        "position_code": "IT012345",
        "position_description": "IT001SFDTFL6",
        "mgr_position_code": "IT01234M",
        "org_level_one_id": "1XFA001",
        "org_level_one_name": "Demo Company",
        "org_level_two_id": "1XFA00123",
        "org_level_two_name": "Tech-Development",
        "org_level_three_id": "1XFA0012304",
        "org_level_three_name": "SF OFFICE"
      },
      "702": {}
    },
    "case_request_table": {
      "901": {
        "id": 901,
        "request_title": "Leave Request",
        "request_category": "",
        "requester_id": null,
        "request": "",
        "request_date": "2023-05-27"
      },
      "902": {}
    }
    // Add other tables as needed
  },
  "session": {
    "currentUser": {
      "id": 101,
      "username": "JohnDoe",
      "token": "someAuthToken"
    }
  },
  "errors": {
    "login": null,
    "fetchData": null
  },
  "UI": {
    "settings": {
      "language": "en",
      "dateFormat": "MM-DD-YYYY"
    }
  }
}



```
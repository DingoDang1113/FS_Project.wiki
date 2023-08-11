# HTML 
* GET / - StaticPagesController#FrontendIndex


# API Endpoints 
## Employees - filter by employees 
* Get all employees: GET /api/employees
* Get a specific employee: GET /api/employees/:id
* Add a new employee: POST /api/employees
* Update an existing employee: PUT /api/employees/:id
* Delete an employee: DELETE /api/employees/:id

## Session 
* Restore session: GET/api/session 
* Login: POST/api/session
* Logout: DELETE/api/session

## HR Cases 
* Get all HR cases: GET /api/hr-cases/:receiver-id 
* Get a specific HR case: GET /api/hr-cases/:id
* Add a new HR case: POST /api/hr-cases
* Update an existing HR case: PUT /api/hr-cases/:id
* Delete an HR case: DELETE /api/hr-cases/:id

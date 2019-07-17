# Employee Api

* Create employee - POST: http://localhost:8080/api/v1/employees
* Update employee - POST: http://localhost:8080/api/v1/employees
* Get all employees - GET: http://localhost:8080/api/v1/employees
* Get employee by id - GET: http://localhost:8080/api/v1/employees
* Delete employee by id- DELETE: http://localhost:8080/api/v1/employees/1

### Request body for create employee:

`{
  "firstName":"alex",
  "lastName":"mark",
  "emailId":"alex.mark@gmail.com"
 }`

### Request body for update employee:

`{
   "id":1
  "firstName":"alex",
  "lastName":"mark",
  "emailId":"alex.mark@gmail.com"
 }`

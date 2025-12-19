# JWT Demo Application in Python

## Application Details

### utils package

#### util.py

-   crypto = sha256_crypt
    -   For password encryption and verification
-   createResult()
    -   For creating consistent JSON response
-   enableJWT()
    -   For enabling JWT authentication

#### db.py

-   getConnection()
    -   For getting MySQL database connection
-   executeQuery()
    -   For executing SQL queries

### routes package

#### users.py

-   signup()
    -   For user signup
-   signin()
    -   For user signin

#### students.py

-   getStudents()
    -   For getting all students
-   getStudent()
    -   For getting a student
-   addStudent()
    -   For adding a student
-   updateStudent()
    -   For updating a student
-   deleteStudent()
    -   For deleting a student

### app.py

-   creates flask application
-   enables JWT authentication
-   registers users and students blueprints
-   handles server internal errors and returns consistent JSON response
-   enable CORS
-   runs the application

## How to install dependencies?

```sh
pip install -r requirements.txt
```

## How to run the application?

```sh
python app.py
```

-   Use postman to test the APIs
    -   Users endpoints:
        -   POST: http://localhost:5000/users/signup
        -   POST: http://localhost:5000/users/signin
    -   Students endpoints:
        -   GET: http://localhost:5000/students
        -   GET: http://localhost:5000/students/1
        -   POST: http://localhost:5000/students
        -   PUT: http://localhost:5000/students/1
        -   DELETE: http://localhost:5000/students?rollno=1

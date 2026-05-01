## Test Plan

**Objectives**: The goal of this test plan is to ensure the proper functionality of the Login Feature; users should be able to log in by using valid credentials and should be redirected to the dashboard. In the case of invalid login details, an error message should be displayed.

**Scope**: The testing will cover the following areas:
- Correct and incorrect email-format handling.
- Correct and incorrect password handling.
- Redirection to the dashboard upon successful login.
- Error message display upon failure of login.

**Responsibilities**: 
- QA Team: Perform testing and deliver a report on the results. 
- Development Team: Responding to feedback, resolving bugs identified during testing, and minor adjustments as necessary.

## User Scenarios

1. **Scenario 1: Successful Login with Correct Details** 
    - A user enters a valid email address and a correct password. The user should be redirected to the dashboard.

2. **Scenario 2: Login Attempt with Invalid Email Format**
    - A user enters the email in an incorrect format and any password. The user should see an error message about invalid email format.

3. **Scenario 3: Login Attempt with Incorrect Password** 
    - A user enters a valid email address and an incorrect password. The user should see an error message indicating incorrect credentials.

4. **Scenario 4: Login Attempt with Empty Fields**
    - A user does not enter any value in either the email or password field or both. The user should see an error message indicating that the fields cannot be left blank.

## Test Data

- Successful Login:
   Email: `testuser@domain.com`, Password: `password123`

- Invalid Email Format:
   Email: `testuser.domain`, Password: `password123`

- Incorrect Password:
   Email: `testuser@domain.com`, Password: `password321`

- Blank Fields:
   Email: ` `, Password: ` `
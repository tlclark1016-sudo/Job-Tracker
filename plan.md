CAPSTONE PLAN: Job-Application Tracker
The Request
Create a job-application tracker that stores job applications, displays their information, and counts how many applications have been submitted for each job role.
Questions to Ask
Question 1: What information should the program track?
Answer: Company name, job role, days since applying, application status, and whether the company replied.
Question 2: Should rejected applications count toward the total?
Answer: Yes. All applications count, regardless of their status.
Question 3: How should applications be grouped?
Answer: Applications should be grouped by job role.
Question 4: What happens when multiple applications have the same job role?
Answer: The program should count all matching applications and display their combined total.
Question 5: What happens when a job role has no applications?
Answer: Only display roles that exist in the array.
Question 6: Should applications with no job role be counted?
Answer:Prevent blank company names and job roles from being submitted through the form.
Inputs
Dynamically generated list of unique roles.
Each application will include the following information:
Company: Text, such as "Brightwater Health".
Role: Text, such as "Data Analyst".
DaysAgo: Number, such as 12.
Status: Text, such as "interview".
Replied: True or false.
The program will also use a list of job roles to include in the report, including roles that have zero applications.
All company names and application records will be invented sample data.
Steps
Identify unique roles from the application records.
Create a list of job roles to include in the report.
Create a function called countApplicationsByRole that counts applications for a selected job role.
Set a counter to zero before counting.
Loop through every application in the array.
Check whether the application has a job role and whether it matches the selected role.
Add one to the counter whenever a matching job role is found, regardless of application status.
Repeat the counting process for each job role.
Display each job role and its total number of applications.
Outputs
Displays existing roles, total applications, and unique role totals.
Example:
Job Application Summary
Data Analyst: 2 applications
Documentation Specialist: 1 application
Customer Support: 2 applications
Medical Billing Specialist: 0 applications
Total Applications: 5
All application statuses will be included in the counts.
Test Cases
Test 1:
Input: Data Analyst, 2 applications (one applied and one rejected).
Expected Result: 2.
Why: Confirms that applications with all statuses are counted.
Test 2:
Input: Documentation Specialist, exactly 1 application.
Expected Result: 1.
Why: Tests that the program correctly counts one matching application.


Call countApplicationsByRole
Print the job role and it’s application count.
Test 3:
A nonexistent role returns zero when checked by the counting function but is not displayed.
Expected Result: 0.
Why: Confirms that a job role without applications displays zero.
Test 4:
Input: An application with a blank job role.
Expected Result: Excluded from the count.
Why: Confirms that incomplete records are not counted.
Pseudocode
// ==========================================
// PART A: Initialize your application data
// ==========================================
START Program
    CREATE an array named `applications`
    STORE 40 sample job application records in the `applications` array
    // Each record contains: company (text), role (text), daysAgo (number), status (text), and replied (boolean)


// ==========================================
// HELPER FUNCTIONS
// ==========================================
START Function isActive(application)
    IF application.status equals "applied" OR application.status equals "interview" THEN
        RETURN TRUE
    ELSE
        RETURN FALSE
    ENDIF
END Function

START Function countApplicationsByRole(selectedRole)
    SET `count` = 0
    FOR EACH `application` IN `applications`
        IF application.role is not empty AND application.role equals selectedRole THEN
            INCREMENT `count` by 1
        ENDIF
    ENDFOR
    RETURN `count`
END Function

START Function toLine(application)
    RETURN formatted text: "[daysAgo] days: [company], [role] ([status])"
END Function


// ==========================================
// PART B: Identify the webpage elements
// ==========================================
LOCATE the webpage element for the active applications list and store reference in `report`
LOCATE the webpage element for the active applications summary text and store reference in `summary`
LOCATE the webpage element for the role breakdown list and store reference in `roleSummary`
LOCATE the webpage element for the overall totals text and store reference in `roleTotal`


// ==========================================
// REPORT FUNCTIONS
// ==========================================
START Function drawReport()
    SET `active` = filter `applications` keeping only records where isActive(application) is TRUE
    SORT `active` in descending order by `daysAgo`
    SET `interviews` = count of records in `active` where status equals "interview"
    SET `appliedOnly` = total count of `active` minus `interviews`

    CLEAR existing content inside the `report` webpage element

    FOR EACH `application` IN `active`
        CREATE a new list item element
        SET the list item text using toLine(application)
        APPEND the list item to the `report` webpage element
    ENDFOR

    SET the `summary` webpage element text to display total active, applied, and interview counts
END Function

START Function drawRoleSummary()
    CREATE an empty list named `roles`

    FOR EACH `application` IN `applications`
        IF application.role is not empty AND `roles` does NOT already contain application.role THEN
            APPEND application.role to `roles`
        ENDIF
    ENDFOR

    CLEAR existing content inside the `roleSummary` webpage element

    FOR EACH `role` IN `roles`
        SET `count` = countApplicationsByRole(role)
        CREATE a new list item element
        SET the list item text to "[role]: [count] applications"
        APPEND the list item to the `roleSummary` webpage element
    ENDFOR

    SET the `roleTotal` webpage element text to display total applications and unique job roles counts
END Function


// ==========================================
// PART C: Display both reports when the program starts
// ==========================================
CALL drawReport() to generate and display the initial active applications report
CALL drawRoleSummary() to generate and display the initial job role summary


// ==========================================
// PART D: Handle the Add Application form
// ==========================================
LOCATE the webpage form element and store reference in `addForm`
LOCATE the webpage text input for company name and store reference in `companyInput`
LOCATE the webpage text input for job role and store reference in `roleInput`

LISTEN for the "submit" event on `addForm`:
    START EventHandler(event)
        PREVENT the browser's default form submission page reload

        GET the text from `companyInput`, remove leading/trailing whitespace, and store in `company`
        GET the text from `roleInput`, remove leading/trailing whitespace, and store in `role`

        IF `company` is empty OR `role` is empty THEN
            EXIT the event handler early without adding a record
        ENDIF

        CREATE a new application record with:
            company = `company`
            role = `role`
            daysAgo = 0
            status = "applied"
            replied = FALSE
        APPEND the new record to the `applications` array

        CALL drawReport() to refresh the active applications report on the webpage
        CALL drawRoleSummary() to refresh the role summary report on the webpage
        RESET `addForm` to clear the text input fields
    END EventHandler

END Program
Changes to Original Plan
Original plan:
Display a predetermined list of job roles, including roles with zero applications.
Final design:
I decided to change it so now the program automatically identifies and displays unique job roles from the applications array.
Reason for the change:
Because automatically identifying job roles is more flexible and requires less maintenance.
Testing results:
Original sample data: 40 applications and 10 unique job roles.
After adding an application with an existing role: 41 applications and 10 unique job roles.
After adding an application with a new role: 42 applications and 11 unique job roles.
Empty array test: 0 applications and 0 unique job roles.

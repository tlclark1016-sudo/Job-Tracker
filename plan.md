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
Answer: The program should display a count of zero.
Question 6: Should applications with no job role be counted?
Answer: No. Applications with a blank job role should be excluded.
Inputs
The program will start with an array named applications containing objects.
Each application will include the following information:
Company: Text, such as "Brightwater Health".
Role: Text, such as "Data Analyst".
DaysAgo: Number, such as 12.
Status: Text, such as "interview".
Replied: True or false.
The program will also use a list of job roles to include in the report, including roles that have zero applications.
All company names and application records will be invented sample data.
Steps
Store job applications in an array of objects.
Create a list of job roles to include in the report.
Create a function called countApplicationsByRole that counts applications for a selected job role.
Set a counter to zero before counting.
Loop through every application in the array.
Check whether the application has a job role and whether it matches the selected role.
Add one to the counter whenever a matching job role is found, regardless of application status.
Repeat the counting process for each job role.
Display each job role and its total number of applications.
Outputs
The program will display a summary of applications grouped by job role.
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
Input: Medical Billing Specialist, 0 applications.
Expected Result: 0.
Why: Confirms that a job role without applications displays zero.
Test 4:
Input: An application with a blank job role.
Expected Result: Excluded from the count.
Why: Confirms that incomplete records are not counted.
Pseudocode
START
Store all job applications in an array.
Store the job roles to include in the report.
Create a function called countApplicationsByRole.
Set count to 0.
For each application in the applications array:
If the application has a job role and the application role matches the selected role:
Add 1 to count
End If.
End For.
Return count.
End Function.
For each role in the job roles list:


End For.
END.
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

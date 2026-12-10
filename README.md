# Activity 2: Student Information Management System | ASP.NET Core MVC

> **Name:** **Monterey, Reine Arabelle L.**
> * **Section:**  BSCS 3-2 
> * **Project Name:** `StudentManagementSystem`

--------------

## How to Open and Run the Project
1. Extract the `.zip` archive to a local folder.
2. Open **Visual Studio** and select *Open a project or solution*.
3. Within the folder, open the solution/project file `StudentManagementSystem.slnx`.
4. Build and run the ASP.NET Core MVC web application and navigate to `Student`.

---------------

## Testing Evidence
| Case | Input | Expected Result | Actual Result | Screenshot| 
|:---|:---|:---|:---|:---|
|**1. Valid Student Registration & Saved Record**| **StudentId:**  2002 <br>**FullName:** Coraline Jones<br>**Course:** Investigative Journalism <br>**YearLevel:** 3<br>**Email:** coraline.not.caroline@gmail.com | // same with input | // same with input | <img src="StudentManagementSystem/Screenshots/sms-1.png" alt="Case 1 - Student Registration and List" width="480"> |
|**2. Invalid Email Address**|  **StudentId:**  1908 <br>**FullName:** Anne Shirley Cuthbert<br>**Course:** English Language Studies <br>**YearLevel:** 3<br>**Email:** annewithan-e | **StudentId:**  1908<br>**FullName:** Anne Shirley Cuthbert<br>**Course:** English Language Studies<br>**YearLevel:** 3<br>**Email:** // displays *Please enter a valid email address.*, and does not save the record. | // same with expected result |<img src="StudentManagementSystem/Screenshots/sms-2.png" alt="Case 2 - Invalid Email Address Format" width="480"> |
|**3. Year Level 5 Input**|  **StudentId:**  1989 <br>**FullName:** Jing-mei Woo<br>**Course:** Advertising and Public Relations<br>**YearLevel:** 5<br>**Email:** callmejune@gmail.com | **StudentId:**  1989<br>**FullName:** Jing-mei Woo<br>**Course:** Advertising and Public Relations <br>**YearLevel:** // displays *The field YearLevel must be between 1 and 4.*, and does not save record. <br>**Email:** callmejune@gmail.com | // same with expected result | <img src="StudentManagementSystem/Screenshots/sms-3.png" alt="Case 3 - Out-of-Range Year Level" width="480"> |

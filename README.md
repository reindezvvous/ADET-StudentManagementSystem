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
|**1. Valid Student Registration**| **StudentId:**  2002 <br>**FullName:** Coraline Jones<br>**Course:** Investigative Journalism <br>**YearLevel:** 3<br>**Email:** coraline.not.caroline@gmail.com | **StudentId:**  2002<br>**FullName:** Coraline Jones<br>**Course:** Investigative Journalism <br>**YearLevel:** 3<br>**Email:** coraline.not.caroline@gmail.com | **StudentId:**  2002<br>**FullName:** Coraline Jones<br>**Course:** Investigative Journalism <br>**YearLevel:** 3<br>**Email:** coraline.not.caroline@gmail.com |![Case 1 - Student Registration and List](Screenshots/sms-1.png) |
|**2. Invalid Email Address**|  **StudentId:**  1908 <br>**FullName:** Anne Shirley Cuthbert<br>**Course:** English Language Studies <br>**YearLevel:** 3<br>**Email:** annewithan-e | **StudentId:**  1908<br>**FullName:** Anne Shirley Cuthbert<br>**Course:** English Language Studies<br>**YearLevel:** 3<br>**Email:** *Please enter a valid email address.* | **StudentId:**  1908<br>**FullName:** Anne Shirley Cuthbert<br>**Course:** English Language Studies <br>**YearLevel:** 3<br>**Email:** *Please enter a valid email address.* |![Case 2 - Invalid Email Address Format](Screenshots/sms-2.png) |
|**3. Year Level 5 Input**|  **StudentId:**  1989 <br>**FullName:** Jing-mei Woo<br>**Course:** Advertising and Public Relations<br>**YearLevel:** 5<br>**Email:** callmejune@gmail.com | **StudentId:**  1989<br>**FullName:** Jing-mei Woo<br>**Course:** Advertising and Public Relations <br>**YearLevel:** *The field YearLevel must be between 1 and 4.*<br>**Email:** callmejune@gmail.com | **StudentId:**  1989<br>**FullName:** Jing-mei Woo<br>**Course:** Advertising and Public Relations<br>**YearLevel:** *The field YearLevel must be between 1 and 4.*<br>**Email:** callmejune@gmail.com | ![Case 3 - Year Level 5](Screenshots/sms-3.png) |
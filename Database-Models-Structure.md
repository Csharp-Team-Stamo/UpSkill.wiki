BaseModel<TKey>:
- TKey Id

Users: 

1. CompanyOwner (sugg. StudentManager)
2. CompanyEmployee (sugg. Student)
3. Coach ???

UpSkillRole : IdentityRole
- 

User : IdentityUser<string>
- FistName
- LastName
- 

Category : BaseModel<int>
- Name

Coach : BaseModel<string>
- FirstName
- LastName
- decimal PricePerSession
- ICollection<LiveSession> Sessions
- ICollection<DateTime> DatesAvailable

Course: BaseModel<int>
- Title
- Description
- Coach Coach
- string VideoUrl

CourseCathegories:
- Course
-
-

Grade: BaseModel<string>
- double Value
- Student Student
- Course Course

LiveSession : BaseModel<string>
- Coach Coach
- Student Student
- DateTime StartDate
- DateTime StartTime
- DateTime EndTime
- TimeSpan Duration
- string Topic
- decimal Price

Invoice : BaseModel<string>
- Due date

Manager : Base<string>
string CompanyName
ICollection<Student> Students

Student : Base<string>
FirstName
LastName
StudentManager Manager
ICollection<StudentCourse> Courses


StudentCourse
- int CourseId
- Course Course

- string StudentId
- Student Student

- double Grade ??? (@Stamo)
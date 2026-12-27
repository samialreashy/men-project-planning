# MEN Project Kickoff: Idea & Data Brainstorming

## Introduction

My project is **ExamReady**, a smart exam planner for students.

Students add their exams, the topics they need to study, and how many hours they can study per day. ExamReady then tells them what to study today and warns them if they are running out of time.

## Project Requirements

This is how ExamReady will meet each requirement:

- **MEN stack:** It will be built with MongoDB, Express and Node.js, with EJS for the pages.
- **Starting point:** It will start from the `men-auth-template`.
- **Three schemas:** User, Exam and Topic. Topic will be embedded inside Exam.
- **Relationship with User:** Each exam will have an `owner`, which is the user who created it.
- **Full CRUD:** Users will be able to create, view, update and delete their exams.
- **Database operation on the other schema:** Users will add topics to an exam and mark them as completed. The topics will be saved through the Exam model.
- **Protected routes:** The `isSignedIn` middleware will protect all exam, topic and study plan pages.
- **Visual theme:** A minimal and modern dashboard in dark blue, white and light gray.

## 1. Brainstorm Project Ideas

- Idea 1: Smart exam planner that builds a daily study plan from your exam dates and topics
- Idea 2: Course section swap platform that matches students who want each other's sections
- Idea 3: Group project tracker that shows how much work each member has done

## 2. Choose a Project

**What is your application about?**

ExamReady is a smart exam planner. It builds a study plan from the student's exam dates, unfinished topics and free hours.

**Who would use your application?**

University and bootcamp students who have several exams close together.

**What problem does your application solve, or what does it help users accomplish?**

When exams are close together, students do not know what to study first or if they have enough time left. Many of them spend too long on one course and run out of time for another.

ExamReady compares the hours they need with the hours they have, and puts the most urgent topics first.

**What are three things users should be able to do in your application?**

- Add their exams with the date, time and location.
- Add study topics to each exam and mark them as completed.
- See a study plan for today, a readiness score for each exam, and a warning if there is not enough time left.

## 3. Brainstorm Your Data

### Your First Additional Schema: Exam

**What details do you need to store?**

- courseCode — String
- courseName — String
- examType — String
- examDate — Date
- location — String
- notes — String
- owner — ObjectId (reference to a User)
- topics — Array of embedded Topic documents

The exam type should have a limited set of possible values:

- Quiz
- Midterm
- Final

### Your Second Additional Schema: Topic

**What details do you need to store?**

- title — String
- estimatedHours — Number
- confidence — String
- isImportant — Boolean
- isCompleted — Boolean
- notes — String

The confidence should have a limited set of possible values:

- Low
- Medium
- High

## 4. Think About Your User Schema

**What additional information, if any, would you like to store about your users?**

- displayName — String
- dailyStudyHours — Number (how many hours the student can study per day)

I would keep the existing username and password fields.

### User Roles (Optional)

**Would your application benefit from different user roles?**

No. Everyone using my application is a student, so one type of user is enough.

**If yes, what would those roles be, and what could each role do?**

Not needed. Each user should only have access to their own exams.

## 5. Think About Relationships

**Which of your schemas will be related to the User schema?**

Exam

**Describe the relationship in a sentence.**

Each exam belongs to the user who created it. A user can have many exams.

## 6. Think About Functionality and Permissions

**Which model will have full CRUD functionality?**

Exam

- Create an exam.
- View all exams and the details of one exam.
- Update an exam.
- Delete an exam.

**What actions should require a user to be signed in?**

Users must be signed in to:

- View their exams.
- Create, update or delete exams.
- Add, complete or remove topics.
- View their study plan.

Only the home, sign-up and sign-in pages should be public.

## 7. Choose a Visual Theme

**Which style would suit your application?**

Minimal and modern, like a dashboard. The first thing users see is what to study today.

**What colors would you like to use?**

- Dark blue
- White
- Light gray
- Green for exams that are on track
- Orange for exams that need attention
- Red for exams without enough study time left

**Are there any websites or applications that inspire you?**

Notion and Todoist.

## 8. Explore Stretch Goals

**Are there any additional features or APIs you would be interested in exploring?**

- An AI feature that reads a course outline and suggests the list of topics.
- Exporting the study plan to Google Calendar.
- Email reminders before each exam.

**How would these features benefit your application's users?**

The AI feature would save students from typing every topic. The calendar and reminders would help them follow the plan without opening the application.

## 9. Start Thinking About User Stories

1. As a student, I want to add my exams with their dates so that I can see all of them in one place.
2. As a student, I want to see a study plan for today so that I know exactly what to study first.
3. As a student, I want to be warned when I do not have enough time left so that I can focus on the most important topics.

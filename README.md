# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

# Date: 08/12/2026
# Register no: 212224240039
# Name: Divya Dharshini S

## Aim

To develop a prompt-based application using ChatGPT that helps students organize their daily tasks and create a personalized study schedule using Large Language Models (LLMs).

## Objectives

1. To understand the concept of prompt-based applications.
2. To design effective prompts for daily task management.
3. To collect user information through a Python application.
4. To generate customized responses using an LLM.
5. To prioritize tasks based on deadlines and importance.
6. To create a practical daily study timetable.
7. To evaluate the usefulness of AI-generated results.

## Problem Statement

Students often have multiple activities such as assignments, examinations, project work, and coding practice. Managing all these activities within limited time can be difficult.

Therefore, an **AI-Based Daily Study Planner** is developed to generate a personalized timetable based on the student's tasks, available time, deadlines, and priorities.

## Application Selected

### AI-Based Daily Study Planner

The application helps students organize their daily activities and generate a suitable study schedule.

### Input

The application collects:

1. Student Name
2. List of Tasks
3. Available Study Hours
4. Important Deadline
5. High-Priority Task
6. Preferred Study Time
7. Daily Study Goal

### Output

The AI generates:

1. Prioritized task list
2. Daily study timetable
3. Time allocation for each task
4. Break periods
5. Deadline-based suggestions
6. Productivity tips
7. Daily goal summary

## Procedure

1. Identify a practical problem related to student time management.
2. Select AI-Based Daily Study Planner as the application.
3. Identify the information required from the user.
4. Design a structured prompt using ChatGPT.
5. Develop a Python program to collect student information.
6. Insert the collected information into the prompt.
7. Send the prompt to the LLM using its API.
8. Receive the AI-generated response.
9. Display the personalized study schedule.
10. Test the application with different inputs.
11. Evaluate the generated output.
12. Modify the prompt to improve the results.

## Prompt

```text
You are an AI Study Planner.

Create a personalized daily study schedule using the
following student information.

Student Name: {name}
Tasks: {tasks}
Available Hours: {hours}
Important Deadline: {deadline}
High Priority Task: {priority}
Preferred Study Time: {working_time}
Daily Goal: {goal}

Requirements:

1. Identify the most important tasks.
2. Arrange tasks based on priority and deadlines.
3. Allocate suitable time for each task.
4. Include short breaks.
5. Complete urgent tasks first.
6. Avoid overloading the student.
7. Generate a clear daily timetable.
8. Provide three study tips.
9. Mention the first task to complete.
10. Keep the schedule practical and realistic.
```

## Python Program

```python
from openai import OpenAI

# Create OpenAI client
client = OpenAI()

# Get student information
name = input("Enter your name: ")
tasks = input("Enter your tasks: ")
hours = input("Enter available study hours: ")
deadline = input("Enter important deadline: ")
priority = input("Enter your high priority task: ")
working_time = input("Enter preferred study time: ")
goal = input("Enter your daily goal: ")

# Create personalized prompt
prompt = f"""
You are an AI Study Planner.

Create a personalized daily study schedule.

Student Name: {name}
Tasks: {tasks}
Available Hours: {hours}
Important Deadline: {deadline}
High Priority Task: {priority}
Preferred Study Time: {working_time}
Daily Goal: {goal}

Requirements:
1. Prioritize tasks based on deadlines.
2. Allocate realistic time for each task.
3. Include short breaks.
4. Generate a clear timetable.
5. Provide three study tips.
6. Avoid overloading the student.
7. Keep the schedule practical.
"""

# Send prompt to the AI model
response = client.responses.create(
    model="gpt-5-mini",
    input=prompt
)

# Display the generated result
print("\n" + "=" * 60)
print("AI DAILY STUDY PLANNER")
print("=" * 60)

print(response.output_text)
```

## Sample Input

```text
Enter your name: Pooja

Enter your tasks:
Java Assignment, Mini Project, Aptitude Practice, DBMS Revision

Enter available study hours: 6

Enter important deadline:
Java Assignment tomorrow

Enter your high priority task:
Java Assignment

Enter preferred study time:
6 PM to 12 AM

Enter your daily goal:
Complete assignments and revise DBMS
```

## Sample Output

```text
============================================================
             AI DAILY STUDY PLANNER
============================================================

PERSONALIZED STUDY PLAN

Student Name: Pooja
Available Time: 6 Hours
Preferred Time: 6 PM – 12 AM

PRIORITY ORDER:

1. Java Assignment
2. Mini Project
3. DBMS Revision
4. Aptitude Practice

DAILY STUDY SCHEDULE:

6:00 PM – 7:30 PM
Java Assignment
- Complete the programming tasks.
- Test the program.

7:30 PM – 7:45 PM
Short Break

7:45 PM – 9:15 PM
Mini Project
- Work on the main project.
- Complete pending tasks.

9:15 PM – 9:30 PM
Short Break

9:30 PM – 10:30 PM
DBMS Revision
- Revise important concepts.
- Practice SQL queries.

10:30 PM – 11:15 PM
Aptitude Practice
- Solve practice questions.
- Review mistakes.

11:15 PM – 11:30 PM
Short Break

11:30 PM – 12:00 AM
Final Review
- Check assignment progress.
- Review completed activities.
- Prepare the next day's tasks.

PRODUCTIVITY TIPS:

1. Complete urgent assignments first.
2. Take short breaks between study sessions.
3. Avoid distractions while studying.

TODAY'S MAIN GOAL:

Complete the Java assignment and make progress
on the mini project.

============================================================
```

## Evaluation

| Evaluation Parameter | Score / 5 |
|---|---:|
| Relevance | 5 |
| Personalization | 5 |
| Clarity | 5 |
| Task Prioritization | 5 |
| Completeness | 4 |
| Practical Usefulness | 5 |
| Creativity | 4 |
| **Overall** | **4.7 / 5** |

## Observation

The application successfully converts student information into a personalized study schedule.

The LLM identifies important tasks, arranges them according to deadlines, allocates time, and suggests suitable breaks.

It was observed that prompts containing clear instructions, user details, deadlines, and output formats generate more relevant and useful responses.

## Conclusion

The experiment demonstrates how prompt-based applications can use Large Language Models to solve practical problems. The AI-Based Daily Study Planner helps students organize their activities, manage study time, and complete important tasks efficiently.

## Result

An **AI-Based Daily Study Planner** was successfully developed using Python and a Large Language Model. The application collects student information, generates a personalized prompt, and produces a structured daily study timetable.

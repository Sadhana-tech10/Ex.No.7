# Ex.No.7 – Develop a Prompt-Based Application Tailored to Personal Needs Using Large Language Models

## DATE: 08/12/2026

## REGISTER NO: 212225240129

## AIM

To develop a prompt-based application using ChatGPT to improve students' academic productivity by organizing assignments, identifying deadline risks, balancing workloads, generating study schedules, and adapting recommendations based on user preferences. To demonstrate the progression from basic to advanced prompt designs and their corresponding outputs.

## AI TOOLS REQUIRED

1. ChatGPT – For prompt creation and response generation.
2. Large Language Model (LLM) – For understanding natural language instructions.
3. Python 3.x – For developing a basic application interface.
4. Visual Studio Code – For writing and executing Python code.
5. Internet Connection – To access ChatGPT and online AI services.
6. JSON – For storing tasks and user preferences locally.

# 1. INTRODUCTION

A Prompt-Based Application uses Large Language Models to understand user instructions and generate useful responses for specific tasks.

In this experiment, an AI-Based Student Academic Workload Balancer is developed to help college students manage multiple academic responsibilities.

College students often have assignments, laboratory records, programming practice, project reviews, seminars, and examinations to complete within limited time.

When several activities have different deadlines, it becomes difficult to decide which task should be completed first. Delaying one activity may also affect the completion of other activities.

To address this problem, the proposed application uses ChatGPT to organize academic activities, divide large assignments into smaller tasks, identify deadline risks, and generate realistic study schedules.

The application also supports schedule modification when a student provides new information or changes their preferences.

The main purpose is to demonstrate how prompt engineering can convert a general-purpose language model into a practical academic planning assistant.

# 2. PROJECT TITLE

**AI-Based Student Academic Workload Balancer and Deadline Recovery Assistant**

## Problem Statement

Students often struggle to manage several academic tasks simultaneously. Traditional task lists simply display pending activities but may not consider task complexity, estimated completion time, importance, and approaching deadlines together.

The proposed application uses ChatGPT to analyze student activities and generate an organized academic work plan.

It identifies urgent tasks, estimates workload, provides suitable study sessions, and modifies the plan when unexpected delays occur.

## Main Objectives

1. Collect academic activities through natural language.
2. Divide large assignments into manageable subtasks.
3. Identify urgent tasks using deadlines and importance.
4. Estimate the workload based on task completion time.
5. Generate a balanced daily and weekly study schedule.
6. Identify possible schedule conflicts.
7. Modify schedules when tasks are delayed.
8. Maintain user preferences for personalized recommendations.
9. Generate daily progress reports.
10. Improve academic planning using AI-generated suggestions.

# 3. AI TOOLS REQUIRED

### ChatGPT

Used to design prompts, understand student instructions, organize academic tasks, and generate personalized study plans.

### Python

Used to create a basic command-line application, collect task details, calculate priority scores, and store user preferences.

### Large Language Model

Used to process natural language instructions and generate context-based recommendations.

### JSON

Used to store task details and user preferences for future use.

# 4. CORE FUNCTIONAL REQUIREMENTS

The application consists of the following modules.

## 1. Academic Task Collector

- Accepts multiple activities through user input.
- Stores task names and deadlines.
- Collects estimated completion time.
- Records task importance.
- Separates academic and personal activities.

## 2. Assignment Breakdown Assistant

- Divides lengthy assignments into smaller subtasks.
- Identifies the main activities involved.
- Suggests a suitable order of completion.
- Helps estimate the effort required for each activity.

## 3. Deadline Risk Analyzer

- Identifies tasks with approaching deadlines.
- Checks the estimated time required to complete each task.
- Highlights tasks that need immediate attention.
- Categorizes tasks as High, Medium, or Low priority.

## 4. Academic Workload Balancer

- Calculates the total pending workload.
- Distributes activities across available study sessions.
- Avoids scheduling more work than the available time.
- Maintains a balance between assignments and revision.

## 5. Deadline Recovery Planner

- Accepts information about delayed activities.
- Identifies the affected tasks.
- Rearranges the remaining schedule.
- Keeps important deadlines as the main priority.

## 6. Smart Study Scheduler

- Creates realistic daily and weekly schedules.
- Includes assignments, programming practice, and examination preparation.
- Adds short breaks.
- Considers available study time.

## 7. Reminder Organizer

- Organizes upcoming academic deadlines.
- Displays pending activities.
- Suggests reminder times.
- Highlights overdue tasks.

## 8. Student Wellness Assistant

- Suggests regular study breaks.
- Recommends suitable screen-time breaks.
- Encourages a balanced study routine.
- Provides general wellness suggestions.

## 9. Preference Adaptation

- Stores the student's preferred study session duration.
- Remembers preferred study hours.
- Adapts future schedules using saved preferences.
- Modifies responses according to user feedback.

## 10. Daily Progress Analyzer

- Displays completed activities.
- Identifies pending assignments.
- Generates daily progress summaries.
- Suggests activities for the next day.

# 5. SYSTEM ARCHITECTURE

The application follows an input-processing-output architecture.

## Working Flow

```mermaid
flowchart TD
    A[Student] --> B[Natural Language Input]
    B --> C[Prompt Processing]
    C --> D[ChatGPT / LLM]
    D --> E[Task Identification]
    E --> F[Academic Planning Modules]
    F --> G[Deadline Risk Analysis]
    F --> H[Assignment Breakdown]
    F --> I[Workload Balancing]
    F --> J[Study Scheduling]
    G --> K[Response Generation]
    H --> K
    I --> K
    J --> K
    K --> L[Display Study Plan]
    L --> M[Student Feedback]
    M --> N[Preference Update]
    N --> D
```

## Architecture Explanation

**1. User Input:** The student enters academic activities using natural language.

**2. Prompt Processing:** The system organizes the instruction into a suitable prompt.

**3. LLM Processing:** ChatGPT understands the task and identifies the required operation.

**4. Task Identification:** The requested activity is categorized into the appropriate module.

**5. Academic Planning:** The system analyzes deadlines, estimated effort, and preferences.

**6. Response Generation:** ChatGPT generates an organized recommendation.

**7. Output Display:** The application presents the generated study plan.

**8. Feedback:** The student provides corrections or additional instructions.

**9. Preference Update:** The application stores updated preferences for future use.

# 6. PROMPT DESIGN AND IMPLEMENTATION

The experiment uses different levels of prompts, beginning with simple instructions and progressing towards advanced prompts.

## LEVEL 1 – BASIC PROMPT

### Definition

Basic Prompting provides a simple instruction to the AI model without additional context or restrictions.

### Prompt

"Help me organize my college assignments and study activities for the day."

### Expected Output

**Daily Academic Activities**

| Activity | Suggested Priority |
|---|---|
| Complete DBMS assignment | High |
| Prepare laboratory record | High |
| Practise Python programs | Medium |
| Revise examination topics | Medium |
| Organize subject notes | Low |

The assistant organizes the activities into a simple task list.

### Observation

The basic prompt generates a general task list but does not consider specific deadlines or estimated completion times.

## LEVEL 2 – PERSONA-BASED PROMPT

### Definition

Persona-Based Prompting assigns a particular role to the AI model to generate responses according to that role.

### Prompt

"Act as an Academic Workload Management Assistant. Help a college student organize assignments, laboratory records, programming practice, project activities, and examination preparation. Identify important activities and suggest a suitable order of completion."

### Expected Output

**Academic Workload Analysis**

1. Complete assignments with approaching submission dates.
2. Finish important laboratory records.
3. Reserve time for programming practice.
4. Prepare for upcoming examinations.
5. Review unfinished activities at the end of the day.

**Recommendation:**

The assistant suggests completing urgent academic responsibilities before flexible activities.

### Observation

Persona-based prompting helps the AI understand its responsibility and produce more focused academic recommendations.

## LEVEL 3 – CONTEXT-BASED PROMPT

### Definition

Context-Based Prompting provides background information about the user and the problem to generate more relevant responses.

### Prompt

"I am a college student managing a DBMS assignment, a Python programming task, a laboratory record, and an upcoming examination. I have approximately three hours of study time each day. My assignment and laboratory record have nearer deadlines than my other activities. Analyze my workload and suggest a practical order for completing these activities."

### Expected Output

**Academic Workload Plan**

| Activity | Priority | Suggested Action |
|---|---|---|
| DBMS Assignment | High | Complete the main questions first |
| Laboratory Record | High | Finish pending experiments |
| Python Programming | Medium | Practise important programs |
| Examination Preparation | Medium | Revise important concepts daily |

**Suggested Strategy:**

- Complete the DBMS assignment first.
- Allocate a separate session for the laboratory record.
- Practise Python during the remaining available time.
- Continue examination preparation through regular revision.

### Observation

Context-Based Prompting generates more relevant suggestions because it considers the student's workload and available time.

## LEVEL 4 – CONSTRAINT-BASED PROMPT

### Definition

Constraint-Based Prompting provides specific rules that the AI model must follow while generating the response.

### Prompt

"Prepare an academic work plan using the following constraints:

1. Include only four major academic activities.
2. Total study time must not exceed three hours per day.
3. Give priority to the nearest deadlines.
4. Include short breaks.
5. Do not create overlapping sessions.
6. Present the result in a table.
7. Include a short explanation of the task order."

### Expected Output

**Daily Study Schedule**

| Time | Activity | Duration |
|---|---|---|
| 5:00 PM – 5:45 PM | DBMS Assignment | 45 minutes |
| 5:45 PM – 6:00 PM | Short Break | 15 minutes |
| 6:00 PM – 6:45 PM | Laboratory Record | 45 minutes |
| 6:45 PM – 7:00 PM | Short Break | 15 minutes |
| 7:00 PM – 7:45 PM | Python Practice | 45 minutes |
| 7:45 PM – 8:00 PM | Progress Review | 15 minutes |

**Observation:**

Constraint-Based Prompting controls the schedule according to the specified time limit and prevents unnecessary activities from being added.

## LEVEL 5 – TASK DECOMPOSITION PROMPT

### Definition

Task Decomposition Prompting instructs the AI model to divide a large activity into smaller and manageable steps.

### Prompt

"Act as an Assignment Planning Assistant. I need to complete a DBMS mini-project report. Divide this assignment into smaller subtasks such as topic selection, requirement analysis, database design, SQL implementation, testing, and documentation. Estimate the effort required for each activity and arrange them in a suitable order."

### Expected Output

**DBMS Mini-Project Task Breakdown**

| No. | Subtask | Estimated Effort |
|---|---|---|
| 1 | Select project topic | 30 minutes |
| 2 | Analyze requirements | 45 minutes |
| 3 | Design database tables | 60 minutes |
| 4 | Write SQL queries | 90 minutes |
| 5 | Test database operations | 60 minutes |
| 6 | Prepare project documentation | 90 minutes |
| 7 | Final review | 30 minutes |

**Recommendation:**

The assignment should be completed in stages. Database design and SQL implementation should be completed before preparing the final report.

### Observation

Task Decomposition Prompting makes large assignments easier to understand and helps students estimate the required workload.

## LEVEL 6 – DEADLINE RECOVERY PROMPT

### Definition

Deadline Recovery Prompting modifies an existing study plan when an unexpected delay or new requirement affects the original schedule.

### Prompt

"My original schedule included a DBMS assignment, Python practice, and examination preparation. I could not complete the DBMS assignment as planned. Modify my remaining schedule without exceeding my available three-hour study time. Keep the assignment as the highest priority and move less urgent activities to later available sessions."

### Expected Output

**Updated Academic Schedule**

| Priority | Activity | Suggested Action |
|---|---|---|
| High | DBMS Assignment | Complete the pending section first |
| Medium | Examination Preparation | Continue with a shorter revision session |
| Medium | Python Practice | Move to the next available study period |

**Updated Planning Strategy:**

1. Identify the unfinished part of the assignment.
2. Allocate the first study session to completing it.
3. Reschedule less urgent programming practice.
4. Maintain examination revision without exceeding the available time.

### Observation

Deadline Recovery Prompting demonstrates how an AI assistant can modify an earlier plan when the user's requirements change.

## LEVEL 7 – ADVANCED ADAPTIVE PROMPT

### Definition

Advanced Adaptive Prompting combines role, context, constraints, task information, and user preferences to generate personalized responses.

### Prompt

"Act as an intelligent Academic Workload Balancer and Deadline Recovery Assistant.

You are helping a college student manage assignments, laboratory records, programming practice, project activities, and examination preparation.

Your responsibilities are:

1. Collect and organize academic activities.
2. Divide lengthy assignments into manageable subtasks.
3. Prioritize tasks using deadlines, importance, and estimated completion time.
4. Identify activities that may not be completed before their deadlines.
5. Prepare a realistic daily and weekly study plan.
6. Detect overlapping activities when complete schedule details are available.
7. Modify schedules when the student reports delays.
8. Suggest suitable study breaks and general wellness habits.
9. Generate completed and pending task reports.
10. Adapt future responses using available user preferences.

Constraints:

- Do not schedule more activities than the student's available study time.
- Do not invent deadlines or completion details.
- Ask for missing information when necessary.
- Keep urgent deadlines as the highest priority.
- Use tables and numbered steps.
- Use simple English.
- Provide practical recommendations instead of unrealistic schedules."

### Expected Output

**AI Academic Workload Assistant**

**1. Task Organization**

The assistant identifies all academic tasks and separates them according to their categories.

**2. Deadline Analysis**

Tasks with approaching deadlines are highlighted and placed at the top of the priority list.

**3. Workload Calculation**

The system compares estimated completion time with available study hours.

**4. Study Schedule**

A timetable is created based on urgency, task duration, and the student's preferences.

**5. Deadline Recovery**

If a task is delayed, the assistant modifies the remaining schedule.

**6. Progress Tracking**

The assistant displays completed activities and pending work.

**7. Personalized Recommendations**

Future study plans are adjusted according to saved preferences and feedback.

### Observation

Advanced Adaptive Prompting combines several prompt engineering techniques into a single application. It produces more organized and context-aware academic recommendations.

# 7. SAMPLE USER INTERACTION

The following example demonstrates how a student interacts with the application.

### User Input 1

"I have a DBMS assignment, a Python practical record, and a seminar presentation to prepare. Help me organize my work."

### Assistant Response

I can help you organize these activities.

First, I need to consider the deadlines and the estimated completion time for each task.

**Suggested Task List**

| Activity | Priority |
|---|---|
| DBMS Assignment | High |
| Python Practical Record | High |
| Seminar Presentation | Medium |

### User Input 2

"My practical record must be completed tomorrow, and my DBMS assignment is due after two days."

### Assistant Response

Based on the deadlines:

1. Complete the Python practical record first.
2. Continue with the DBMS assignment.
3. Allocate a separate session for seminar preparation.

The practical record receives the highest priority because it has the nearest deadline.

### User Input 3

"I could not finish the practical record. Modify the plan."

### Assistant Response

**Updated Plan**

- Continue with the unfinished practical record.
- Move the DBMS assignment to the next available session.
- Reschedule seminar preparation to a later suitable time.

The updated plan maintains the nearest submission deadline as the main priority.

### Observation

This interaction demonstrates natural language understanding, task prioritization, deadline recovery, and iterative prompting.

# 8. INPUT – PROCESS – OUTPUT MODEL

The application follows the IPO model.

### Input

- Student task details.
- Assignment deadlines.
- Estimated completion time.
- Available study hours.
- Task importance.
- User preferences.
- Feedback and updated requirements.

### Process

1. Accept the natural language input.
2. Identify the academic activities.
3. Divide large tasks into subtasks.
4. Analyze deadlines and importance.
5. Calculate workload.
6. Prepare suitable prompts.
7. Generate recommendations using ChatGPT.
8. Modify the schedule based on feedback.

### Output

- Organized academic task list.
- Task priority report.
- Assignment breakdown.
- Deadline risk analysis.
- Daily and weekly timetable.
- Updated study schedule.
- Progress summary.
- Personalized recommendations.

# 9. PYTHON PROTOTYPE IMPLEMENTATION

The following Python program demonstrates the local task management and prompt generation functionality.

It stores academic tasks, calculates priority scores, saves student preferences, and generates prompts that can be submitted to ChatGPT.

### Python Code

```python
import json
from pathlib import Path

TASK_FILE = Path("academic_tasks.json")
PROFILE_FILE = Path("student_profile.json")


def load_data(file, default):
    try:
        if file.exists():
            return json.loads(
                file.read_text(encoding="utf-8")
            )
    except (OSError, json.JSONDecodeError):
        print("Unable to read saved data.")

    return default


def save_data(file, data):
    file.write_text(
        json.dumps(data, indent=4),
        encoding="utf-8"
    )


tasks = load_data(TASK_FILE, [])

profile = load_data(
    PROFILE_FILE,
    {
        "study_hours": 3,
        "session_minutes": 45,
        "break_minutes": 10
    }
)


def calculate_priority(task):

    days = task["days_left"]
    importance = task["importance"]

    if days < 0:
        urgency = 6
    elif days == 0:
        urgency = 5
    elif days <= 2:
        urgency = 4
    elif days <= 4:
        urgency = 3
    elif days <= 7:
        urgency = 2
    else:
        urgency = 1

    score = (importance * 2) + urgency

    if score >= 13:
        return score, "High"

    elif score >= 9:
        return score, "Medium"

    return score, "Low"


def add_task():

    name = input("Enter task name: ")

    try:
        days = int(input("Days remaining: "))
        importance = int(
            input("Importance (1 to 5): ")
        )

        effort = float(
            input("Estimated hours required: ")
        )

        if not 1 <= importance <= 5:
            print("Importance must be between 1 and 5.")
            return

        if effort <= 0:
            print("Effort must be greater than zero.")
            return

        task = {
            "name": name,
            "days_left": days,
            "importance": importance,
            "effort_hours": effort,
            "completed": False
        }

        tasks.append(task)
        save_data(TASK_FILE, tasks)

        print("Task added successfully.")

    except ValueError:
        print("Enter valid numeric values.")


def view_tasks():

    pending = [
        task for task in tasks
        if not task["completed"]
    ]

    if not pending:
        print("No pending tasks.")
        return

    pending.sort(
        key=lambda task: calculate_priority(task)[0],
        reverse=True
    )

    print("\nACADEMIC TASK PRIORITY REPORT")

    for task in pending:

        score, level = calculate_priority(task)

        print("\nTask:", task["name"])
        print("Days Remaining:", task["days_left"])
        print("Estimated Hours:", task["effort_hours"])
        print("Priority:", level)
        print("Priority Score:", score)


def update_preferences():

    try:
        hours = float(
            input("Available study hours per day: ")
        )

        session = int(
            input("Preferred study session minutes: ")
        )

        breaks = int(
            input("Preferred break minutes: ")
        )

        if hours <= 0 or session <= 0 or breaks < 0:
            print("Invalid preference values.")
            return

        profile["study_hours"] = hours
        profile["session_minutes"] = session
        profile["break_minutes"] = breaks

        save_data(PROFILE_FILE, profile)

        print("Preferences updated successfully.")

    except ValueError:
        print("Please enter valid values.")


def build_academic_prompt():

    pending = [
        task for task in tasks
        if not task["completed"]
    ]

    if not pending:
        print("Add pending tasks first.")
        return

    pending.sort(
        key=lambda task: calculate_priority(task)[0],
        reverse=True
    )

    prompt = f"""
Act as an Academic Workload Balancer.

My pending academic tasks are:

{json.dumps(pending, indent=4)}

My preferences are:

{json.dumps(profile, indent=4)}

Your tasks:

1. Analyze task deadlines and importance.
2. Identify high-priority assignments.
3. Compare estimated effort with available study time.
4. Prepare a realistic daily study schedule.
5. Include the preferred break duration.
6. Identify tasks that may require rescheduling.
7. Suggest a deadline recovery plan when needed.

Do not invent missing deadlines or completed activities.

Use tables and simple English.
"""

    print("\nCOPY THIS PROMPT INTO CHATGPT:\n")
    print(prompt)


def mark_completed():

    view_tasks()

    try:
        name = input("\nEnter completed task name: ")

        for task in tasks:
            if task["name"].lower() == name.lower():
                task["completed"] = True
                save_data(TASK_FILE, tasks)

                print("Task marked as completed.")
                return

        print("Task not found.")

    except Exception as error:
        print("Unable to update task:", error)


def progress_report():

    completed = [
        t for t in tasks
        if t["completed"]
    ]

    pending = [
        t for t in tasks
        if not t["completed"]
    ]

    print("\nDAILY PROGRESS REPORT")

    print("\nCompleted Tasks:")
    for task in completed:
        print("-", task["name"])

    print("\nPending Tasks:")
    for task in pending:
        print("-", task["name"])

    print("\nTotal Tasks:", len(tasks))
    print("Completed:", len(completed))
    print("Pending:", len(pending))


def main():

    while True:

        print("\n===== STUDENT WORKLOAD BALANCER =====")
        print("1. Add Academic Task")
        print("2. View Priority Report")
        print("3. Generate ChatGPT Prompt")
        print("4. Update Student Preferences")
        print("5. Mark Task Completed")
        print("6. Daily Progress Report")
        print("7. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            add_task()

        elif choice == "2":
            view_tasks()

        elif choice == "3":
            build_academic_prompt()

        elif choice == "4":
            update_preferences()

        elif choice == "5":
            mark_completed()

        elif choice == "6":
            progress_report()

        elif choice == "7":
            print("Thank you for using the application!")
            break

        else:
            print("Invalid choice.")


if __name__ == "__main__":
    main()
```

### Sample Application Output

```text
===== STUDENT WORKLOAD BALANCER =====

1. Add Academic Task
2. View Priority Report
3. Generate ChatGPT Prompt
4. Update Student Preferences
5. Mark Task Completed
6. Daily Progress Report
7. Exit

Enter your choice: 1

Enter task name: Python Assignment
Days remaining: 1
Importance (1 to 5): 5
Estimated hours required: 2

Task added successfully.
```

### Sample Priority Report

```text
ACADEMIC TASK PRIORITY REPORT

Task: Python Assignment
Days Remaining: 1
Estimated Hours: 2.0
Priority: High
Priority Score: 14
```

### Sample Preference Storage

```json
{
    "study_hours": 3,
    "session_minutes": 45,
    "break_minutes": 10
}
```

# 10. EVALUATION OF PROMPT DESIGNS

| Prompt Design | Relevance | Clarity | Organization | Personalization |
|---|---|---|---|---|
| Basic | Good | Good | Basic | Low |
| Persona-Based | Very Good | Very Good | Good | Medium |
| Context-Based | Excellent | Excellent | Very Good | High |
| Constraint-Based | Excellent | Excellent | Excellent | Medium |
| Task Decomposition | Excellent | Very Good | Excellent | High |
| Deadline Recovery | Excellent | Excellent | Excellent | High |
| Advanced Adaptive | Excellent | Excellent | Excellent | High |

# 11. TESTING AND OBSERVATIONS

The following test cases are used to evaluate the expected behavior of the application.

| Test Case | Input | Expected Behaviour |
|---|---|---|
| TC01 | Add a new academic task | Task is saved successfully. |
| TC02 | Enter an important task | High priority is assigned when appropriate. |
| TC03 | Enter a near deadline | The task receives a higher urgency score. |
| TC04 | Add multiple assignments | Tasks are arranged by priority. |
| TC05 | Generate an academic prompt | A structured prompt is displayed. |
| TC06 | Update study preferences | New preferences are saved. |
| TC07 | Complete a pending activity | Task status changes to completed. |
| TC08 | Generate a progress report | Completed and pending tasks are displayed. |
| TC09 | Enter invalid importance | The system rejects the input. |
| TC10 | Enter negative effort | The system rejects the input. |

## Observations

1. Basic prompts generated general academic task lists.
2. Persona-Based Prompting produced role-specific planning suggestions.
3. Context-Based Prompting improved the relevance of the schedules.
4. Constraint-Based Prompting helped control the workload.
5. Task Decomposition made large assignments easier to manage.
6. Deadline Recovery Prompting modified earlier schedules when new information was provided.
7. Advanced Adaptive Prompting combined multiple features into a single assistant.
8. Python storage maintained task information and student preferences locally.
9. The generated prompts could be used with ChatGPT to obtain further recommendations.
10. User feedback helped improve the quality of future study plans.

# 12. ADVANTAGES

1. Organizes multiple academic responsibilities.
2. Helps identify urgent assignment deadlines.
3. Divides large tasks into smaller activities.
4. Supports realistic study planning.
5. Helps recover from delayed tasks.
6. Provides personalized recommendations.
7. Stores user preferences locally.
8. Generates daily progress reports.
9. Supports natural language interaction.
10. Demonstrates practical prompt engineering applications.

# 13. LIMITATIONS

1. The quality of recommendations depends on the information provided by the user.
2. Incorrect deadlines may result in unsuitable schedules.
3. The Python prototype requires user input to update task status.
4. Actual push notifications require calendar or reminder service integration.
5. Persistent task storage is limited to the local JSON files.
6. ChatGPT API integration requires an API key if direct automated responses are needed.
7. Generated study schedules should be reviewed by the student before following them.

# 14. FUTURE ENHANCEMENTS

1. Integrate Google Calendar for automatic event synchronization.
2. Add notifications for approaching assignment deadlines.
3. Develop a graphical user interface.
4. Introduce voice-based task entry.
5. Add weekly academic performance reports.
6. Connect a database for storing large task records.
7. Integrate a progress dashboard.
8. Add multilingual interaction.
9. Provide automatic schedule recovery after unexpected delays.
10. Add downloadable study plans.

# 15. APPLICATIONS

- College assignment management.
- Laboratory record planning.
- Examination preparation.
- Programming practice scheduling.
- Mini-project development.
- Seminar and presentation preparation.
- Daily academic workload management.
- Personal productivity planning.

# 16. CONCLUSION

In this experiment, an AI-Based Student Academic Workload Balancer and Deadline Recovery Assistant was designed using ChatGPT and prompt engineering techniques.

Different prompt designs, beginning with basic prompting and progressing towards advanced adaptive prompting, were implemented to organize academic activities, divide lengthy assignments, identify approaching deadlines, balance workloads, and modify study schedules.

A Python-based prototype was also developed to collect academic tasks, calculate priority scores, save student preferences, generate prompts, and track completed and pending activities.

The experiment demonstrated that providing context, constraints, task details, and user feedback improves the quality and relevance of AI-generated academic recommendations.

It also showed how Large Language Models can be used to solve practical time-management and academic planning problems.

# RESULT

Thus, the prompt-based Student Academic Workload Balancer and Deadline Recovery Assistant was successfully designed using ChatGPT. Different levels of prompt engineering were implemented to organize academic tasks, analyze deadlines, balance workloads, generate study plans, and modify schedules based on user feedback. A Python prototype was developed to store task details and user preferences. The experiment demonstrated the practical use of Large Language Models in developing personalized academic productivity applications.

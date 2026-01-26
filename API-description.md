# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: *Write your description here*

Nowadays life is fast, and it’s easy to lose track of routines like studying, exercising, or drinking enough water. When progress is not visible, people often stop after a few days. To help with this, we are building a **Habit Tracker Web API**.

The Habit Tracker Web API provides a simple interface to store and manage habit data. It keeps a clear record of habits, completion logs (when a habit was done), and reminder settings. Using this data, the API can return progress information such as the current streak and longest streak for each habit.

The API is only one part of a larger system. In a realistic setup, a separate web client would use the API to show the user interface, and an automated background service could use the API to trigger reminders or create summaries. For this project, we focus mainly on two features: reminders and streak tracking. Other features like rewards or sharing progress can be added later as optional extensions.

classDiagram
  class User
  class Habit
  class CompletionRecord
  class Reminder
  class Notification

  User "1" --> "0..*" Habit : owns
  Habit "1" --> "0..*" CompletionRecord : has
  Habit "1" --> "0..*" Reminder : has
  Reminder "1" --> "0..*" Notification : triggers

  note for Habit "Streak (current/longest) is computed from CompletionRecords"

## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Identify and define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2:

The tracker API will allow the user to create an account through a mobile application, desktop application, or website. The user can enter details about themselves that make the profile identifiable. For example, the user can enter their first name, last name, age, etc. 

The tracker interface will allow the user to create a tracker for a habit, and the API will then save all the information about that tracker. Among this information is the name of the habit, an icon, a due date, and a description. The API will then notify the user before the due date, and when the user marks the habit as done for that day, the habit tracker will increment the counter by one. If the user failed to complete their goal for that day, the tracker will reset. 

A user can create a habit from scratch or choose from a preset of habit trackers. Those presets can be helpful because it allows the API to provide more customization and tracking for the user. For example, a preset for step counter or water consumption can be provided by the API to the user, which will allow the API to fetch the step count from the user’s tracking devices or split the water consumption into smaller portions per day (Glasses of x amount of mL). 

The habit tracker API can have a reward system to motivate the user to stick to their habits. For example, grant a medal for following the same habit for x number of days, drinking a certain amount of water, completing x number of steps per week or month. Moreover, to motivate the user, the API can allow profile sharing between different users. For example, a user can add another user as a friend, and they can share their goals and accomplishments together. 

<img width="1356" height="630" alt="Screenshot 2026-01-26 at 20 21 27" src="https://github.com/user-attachments/assets/c82ea959-da85-47e1-8317-60fb84abb105" />

---

## API consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

### Client: Habit Tracking Web Application

The primary client of the Habit Tracking API can manage the daily habits of the user. After authentication, the client can list a user's habits through the API, using a GET request.

When a user wants to create a new habit, the client sends a request to the API to create a habit. Each day, the user marks habits as completed. The client also queries streak information provided by the API to display current streaks for each habits.

**Example API interactions**
- `POST /users/{user_id}/habits`            -> create a habit for a user
- `GET  /users/{user_id}/habits`            -> list all habits for a user
- `POST /users/{user_id}/habits/{habit_id}/checkins` -> mark a habit as completed for the day
- `GET  /users/{user_id}/habits/{habit_id}/streak`   -> retrieve current and longest streak

### Service: Automated Reminder and Analytics

This service is a backend component that operates without direct user interaction. Its purpose is to generate habit reminders and compute usage analytics by consuming the Habit Tracking API.

The service creates scheduled requests to retrieve active habits and evaluate daily completion status. If no completion is recorded for a habit on the current day, the service sends a notification. For analytics, the service consumes historical completion and streak data to compute some metrics, such as completion rates and average streak lengths, to send emails to the user every week/month, for example, to reflect on the weekly/monthly progress.

**Example API interactions**
- `GET  /users/{user_id}/habits`            -> list all habits for a user
- `GET  /users/{user_id}/habits/{habit_id}/streak`   -> retrieve current and longest streak



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API. 

Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

### Habitify (API documentation: https://docs.habitify.me/)

Habitify's REST API tracks and manages habits with resources like habits, notes, actions, and journal. It is organized around predictable URLs, JSON responses, standard HTTP codes and nouns.

**Key resources:**

- Habits: Used to  list all habits, get specific habit
   - Status: Used to get and change the status of specific the habit
   - Logs: Used to get, delete, add habit logs
- Journal: Used to get filtered list of habits
- Notes: You can add, get, and delete notes from habits
- Actions: Used to get, create, update and delete actions        

**Some detailed functionality:**

- Get list habits (GET /habits): returns array of habits
- Get status (GET /status/:habit_id): returns status of specific habit (in_progress, completed, skipped, none, failed)
- Add progress (POST /logs/:habit_id): Marks habits as succeeded
- Update action (PUT actions/:habit_id/:action_id): Update action from a specific habit
- Delete notes (DELETE /notes/:habit_id): Delete all notes from a specific habit

**Classification:** CRUD REST, It has resource nouns like /habits/:habit_id and /logs/:habit_id with HTTP CRUD operations. It supports GET for example listing details, and status, POST for adding habits, actions and notes, PUT for updating status and actions, and DELETE for removing notes, logs, and actions.

**Client:** Habitify is its own personalized habit tracker application that allows users to track their everyday routines. It has desktop, mobile and smart watch application, which uses limited functionality of the API. It shows habits filtering them for today with target_date=today, it shows all habits for that day with GET /journal. It shows completed habits and habits in progress with check status (GET /status/:habit_id).



---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---


# Resources allocation
|**Task** | **Student**|**Estimated time [Hours]**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|Writing API uses|Abdulmomen Ghalkha|2| 
|||| 
|||| 
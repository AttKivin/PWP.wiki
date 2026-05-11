# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
:pencil2: HabitHub Client is browser-based application for personal habit tracking. Its goal is to help users build routines through simple daily actions:

- Create Habits
- Log once completed
- Set reminders
- Monitor consistency with streak, weekly, and monthly statistics

A user would use this application because it provides a fast way to log your habits. Clear feedback and analytics of user's progress and consistency. 

The RESTful API behind the client provides CRUD operations for:

- Users: Create account, read profile, update profile, delete account
- Habits: Create, list, read, update, delete, active status, name
- Reminders: create, list by habit, read, update, delete
- Tracking logs: Create (log when habit is completed), list by habit, read, delete

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

## Use case diagram

## Use case diagram

```mermaid
flowchart LR
    U([User])

    subgraph Authentication
        A1([Create account])
        A2([Sign in])
        A3([Sign out])
    end

    subgraph Dashboard
        D1([View dashboard])
        D2([Log habit completion])
    end

    subgraph Habits
        H1([Create habit])
        H2([Edit habit])
        H3([Delete habit])
        H4([Open reminders])
    end

    subgraph Reminders
        R1([Create reminder])
        R2([Edit reminder])
        R3([Delete reminder])
    end

    subgraph Settings
        S1([Open settings])
        S2([Edit profile])
        S3([Delete account])
    end

    U --> A1
    U --> A2
    U --> A3
    U --> D1
    U --> D2
    U --> H1
    U --> H2
    U --> H3
    U --> H4
    U --> R1
    U --> R2
    U --> R3
    U --> S1
    U --> S2
    U --> S3
```
**API resources for the use cases**

- Create account -> `/users`
- Sign in -> `/users` collection is searched by email
- View dashboard -> `/users/{userId}/habits`
- Compute dashboard tracking metrics -> `/users/{userId}/habits/{habitId}/tracking`
- Create habit -> `/users/{userId}/habits`
- Edit or delete habit -> `/users/{userId}/habits/{habitId}`
- Log habit completion -> `/users/{userId}/habits/{habitId}/tracking`
- Open reminders of one habit -> `/users/{userId}/habits/{habitId}` and `/users/{userId}/habits/{habitId}/reminders`
- Create reminder -> `/users/{userId}/habits/{habitId}/reminders`
- Edit or delete reminder -> `/users/{userId}/habits/{habitId}/reminders/{reminderId}`
- View or edit profile -> `/users/{userId}`
- Delete account -> `/users/{userId}` after deleting nested reminders, tracking logs, and habits
---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://zapier.com/blog/best-wireframe-tools/">https://zapier.com/blog/best-wireframe-tools/</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

## GUI layout

```mermaid
flowchart TB
    A[Browser window]

    A --> B[Left sidebar]
    A --> C[Main content]

    B --> B1[HabitHub logo and tagline]
    B --> B2[Dashboard navigation link]
    B --> B3[Habits navigation link]
    B --> B4[Settings navigation link]
    B --> B5[Current user info]
    B --> B6[Logout / switch user]

    C --> C1[Flash message area]
    C --> C2[Page header]
    C --> C3[Cards and summary panels]
    C --> C4[Forms]
    C --> C5[Tables / lists]
    C --> C6[Footer]
```

```mermaid
flowchart TB
    A[Login page]
    A --> B[Brand section]
    A --> C[Sign in card]
    A --> D[Create account card]

    B --> B1[HabitHub title]
    B --> B2[Short app description]

    C --> C1[Email input]
    C --> C2[Sign in button]

    D --> D1[First name input]
    D --> D2[Last name input]
    D --> D3[Email input]
    D --> D4[Create account button]
```

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (show the possible screens that you can access from one specific screen, that is a hierarchy of screens)

</bloquote>

</details>

---

## Screen workflow

```mermaid
flowchart TD
    A[login.html] --> B[dashboard.html]

    B --> C[habits.html]
    B --> D[settings.html]

    B --> E[Log habit completion]
    E --> B

    C --> C1[Create habit]
    C --> C2[Edit habit]
    C --> C3[Delete habit]
    C --> F[reminders.html for selected habit]

    F --> F1[Create reminder]
    F --> F2[Edit reminder]
    F --> F3[Delete reminder]
    F --> C

    D --> D1[Edit profile]
    D --> D2[Delete account]
    D --> A

    C --> B
    D --> B
```

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

Login page:
<img width="1907" height="892" alt="kuva" src="https://github.com/user-attachments/assets/2cdeebca-174b-4a61-b0c3-9b09a267f9fb" />

Dashboard page:
<img width="1897" height="892" alt="kuva" src="https://github.com/user-attachments/assets/bc78197e-94e0-48a5-bae1-4c5de151d23f" />

Habits page:
<img width="1880" height="882" alt="kuva" src="https://github.com/user-attachments/assets/c526822d-8bc9-4e8a-a396-8f642de940a3" />

---


# Auxiliary Service

## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---

:pencil2: The auxiliary service is a Reminder Service for the Habit Tracker API. Its goal is to automatically check habit reminder times and notify when a habit reminder should be triggered.

The service runs as a separate Flask application on port 5001. It uses APScheduler to run a background task every 30 seconds. During each task, it sends HTTP requests to the main Habit Tracker API using an API key. First, it retrieves all users from /api/users/. Then, for each user, it follows the habit link from the API response and retrieves that user’s habits.

The service compares each habit’s reminder_time with the current time. If the times match, it prints a reminder message containing the habit name and the user’s email address.

The client application does not directly communicate with this service. The client manages users and habits through the main API, while the reminder service works independently in the background by consuming data from the API. This keeps scheduled reminder checking separate from the main API request handling.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>
<img width="1167" height="2934" alt="Flowchart drawio" src="https://github.com/user-attachments/assets/d9c1db4c-5a7a-4038-b46f-fde6303e6eb2" />


---

:pencil2: 

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---


# Use of AI

---

:pencil: Used chatGPT 5.4 to generate code for the client. CSS and HTML files were mostly fully generated with it with some fine tuning. Use case diagram was made with help of ChatGPT 5.4 to add boxes

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Client implementation and writing wiki|Atte Kiviniemi|16h| 
|Aux Service Implmentation|Abdulmomen Ghalkha|2h| 
|Aux Service Documentation including README.md|Aleem Ud Din|3h| 
|Manually testing client with the deployed API|Hatem ElKharashy|1h| 
|||| 
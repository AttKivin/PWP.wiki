# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*
| Resource name        | Resource url                                                                 | Resource description                                              | Supported Methods        | Implemented |
|:--------------------:|:-----------------------------------------------------------------------------:|:------------------------------------------------------------------:|:------------------------:|:-----------:|
| UserCollection       | `/users/`                                                                    | Collection of all users. Allows listing users and creating a new user. | GET, POST               | Yes         |
| UserItem             | `/users/<user:user>/`                                                         | A single user resource. Allows retrieving, updating, and deleting a user. | GET, PUT, DELETE        | Yes         |
| HabitCollection      | `/users/<user:user>/habits/`                                                  | Collection of habits belonging to a specific user.                | GET, POST               | Yes         |
| HabitItem            | `/users/<user:user>/habits/<habit:habit>/`                                  | A single habit belonging to a specific user.                      | GET, PUT, DELETE        | Yes  |
| ReminderCollection   | `/users/<user:user>/habits/<habit:habit>/reminders/`                        | Collection of reminders belonging to a specific habit.            | GET, POST               | Yes         |
| ReminderItem         | `/users/<user:user>/habits/<habit:habit>/reminders/<reminder:reminder>/`      | A single reminder belonging to a specific habit.                  | GET, PUT, DELETE        | Yes         |
| TrackingCollection   | `/users/<user:user>/habits/<habit:habit>/tracking/`                         | Collection of tracking entries belonging to a specific habit.     | GET, POST               | Yes         |
| TrackingItem         | `/users/<user:user>/habits/<habit:habit>/trackings/<tracking:tracking>/`      | A single tracking entry belonging to a specific habit.            | GET, PUT, DELETE        | Yes         |



---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
The repo uses **Pytest** to run tests on the project. Pytest is a third party module that can be installed from pip. The setup is simple, first a fixture is created and then several test functions are implemented to test different parts of the code. Those test functions take the fixture as an argument, and this is how Pytests knows which functions to run for tests. Instead of implementing the **fixture** in the test files, a separate file called **conftest** is used to define the fixtures. Those fixtures are automatically shared between test files.
All the test files are under **_tests_** directory, and by running the following command **Pytest** will run all the tests and collect the coverage data

`python3 -m pytest --cov=habithiub`

The tests are split into three files:
* test_db : Tests the creation of the database and filling it with some data. The target here is to make sure that data are added into the database correctly. The tests focus on creating a single object of each model and inserting it in the database. There is also a separate test function that adds multiple entries in the database
* test_entries : Tests in this file work on **Resources**. Each function will create an HTTP request and check the response from the web application. The test functions mainly checks for the response code and the json object
* test_validation : Tests in this file make sure that **schemas** work as expected. That is when a valid json object is created and passed to the validate function, the schema will not raise an error.

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

## Addressability

Addressability means that every interesting aspect in our system is exposed through a unifor resource identifier (URI).

Our API design achieves full addressability:

- Each user is uniquely addressable:  
  `/users/1/`
- Each habit is uniquely addressable within the context of a user:  
  `/users/1/habits/5/`
- Each reminder:  
  `/users/1/habits/5/reminders/2/`
- Each tracking entry:  
  `/users/1/habits/5/trackings/3/`

## Uniform Interface

The API follows REST principles by using HTTP methods with resources.

### GET
- Retrieves a representation of a resource.
**Example:**
<pre>
python
class HabitItem(Resource):
    """Resource for managing a single habit."""

    @require_api_key
    @cache.cached()
    def get(self, user, habit):
        """GET request"""
        _check_habit_owner(user, habit)
        return habit.serialize()
</pre>


### POST
- Creates a new resource within a collection.
**Example:**
<pre>
class UserCollection(Resource):
    def post(self):
        if not request.json:
            raise UnsupportedMediaType
        try:
            validate(request.json, User.json_schema())
        except ValidationError as e:
            raise BadRequest(description=str(e))

        user = User()
        ...
        ...
        ...
        location = api.url_for(UserItem, user=user)
        return Response(status=201, headers={"Location": location})

</pre>

### PUT
- Updates an existing resource by replacing its data with the request body.


### DELETE
- Deletes an existing resource permanently.

Each HTTP method is used according to its intended REST semantics, ensuring a correct and uniform interface.

## Statelessness
- Statelessness refers to the fact that the server doesn't store client state.
- Each request contains all the necessary information to process it, and therefore sending the same request would give the same result.

**Example:**
The request `GET /users/1/habits/5/` contains all the information to process it. The method `GET`, the user id `1`, and the habit id `5`. Sending the request more than once would result in the same response.


## Connectedness
The connectedness property means that resources provide links to related resources and allow the clients to navigate through the representations they receive. So each response would include hyperlinks that provide guidance to clients on possible actions. 
In our API, connectedness is achieved by:

- Providing links to related resources in response representations (e.g. user responses include links to habits, and habit responses include links to reminders and tracking entries).
- Hierarchical URI design, so resources are connected in a clear structure User->Habit->Reminder or Tracking.
- Providing location headers when a new resource is created: `return Response(status=201, headers={"Location": location})`.

While the API does not implement full action-driven hypermedia, it provides basic HATEOAS-style links that allow clients to discover and navigate related resources without hardcoding URIs.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

We have four custom converters (UserConverter, HabitConverter, ReminderConverter, TrackingConverter), which are registered in the app factory. Each implements two functions. First is to_python(id), which queries db.session.get(Model, id) and raises 404 if not found. Second one to_url(obj), which return string(obj.id) All URL parameters user a converter. 

Converters eliminate need for DB lookups and 404 checks from every resource method. It enables passing objects directly to url_for(). When a request arrives at /api/users/21/habits/8/reminders/4, Flask needs to run three converters, before knowing whether request is valid one. Converters do not check ownership. For example, request /api/users/3/habits/123/, where habit 123 will go through converter even thought it does not belong to user 3. Ownership of certain habit is called later inside resource method.

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

We used JSON Schema to validate the request bodies for the main API resources: `User`, `Habit`, `Reminder`, and `Tracking`. Each schema defines the required fields, expected data types, and basic format constraints. All schemas set `additionalProperties` to `false` to prevent clients from sending extra or unexpected fields.

The user schema requires `first_name`, `last_name`, and `email` as non-empty strings, with length limits applied. The email field uses the built-in `email` format to ensure a valid email structure.

The habit schema requires a `name` field and allows an optional `active` boolean field.

The reminder schema requires `reminded_time` as a string, an additional validation is done in the model to enforce the `HH:MM` 24-hour format. 

The tracking schema requires `log_time` as a string using the `date-time` format. The model then parses the value to ensure it represents a valid timestamp before storing it. These schemas provide a clear and strict contract for input validation and help catch invalid data before it is processed by the application.


 
---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

The API uses Flask-caching with FileSystemCache. No explicit timeout is configured, so the default timeout of 5 minutes applies to all responses, which is reasonable balance for habit API data that changes infrequently. 

GET Endpoint | What is cached | Why
-- | -- | --
GET `/api/users/` | Full user list | Avoids full table scan on every read
GET `/api/users/<user>/` | Single user profile | Stable between edits
GET `/api/users/<user>/habits/` | User's habit list | Most frequently read endpoint in the app
GET `/api/users/<user>/habits/<habit>/` | Single habit | Read far more often than modified
GET `/api/users/<user>/habits/<habit>/reminders/` | Reminder list | Set once, rarely changed
GET `/api/users/<user>/habits/<habit>/reminders/<reminder>/` | Single reminder | Near-immutable after creation
GET `/api/users/<user>/habits/<habit>/tracking/` | Tracking log list | Read-heavy, e.g. for progress views
GET `/api/users/<user>/habits/<habit>/tracking/<tracking>/` | Single log entry | Never modified after creation

Cache is invalidated immediately on every modification with _clear_cache() helpers:

- PUT clears item and collection, which is called after commit
- DELETE clears item and collection cache, which is called before deletion so url_for() can still build the collection URL from the live object
- POST clears collection cache only (no them cache exists yet for a new resource)


---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

We implemented a simple API key–based authentication mechanism to secure the API. Authentication is handled using a custom `require_api_key` decorator. This decorator checks every incoming request for an `X-API-KEY` header and compares it to a predefined server-side API key.

If the header is missing or the key is incorrect, the API returns a `401 Unauthorized` error and the request is rejected. This ensures that only authorized clients can access the API.

The `require_api_key` decorator is applied to all resource endpoints (`User`, `Habit`, `Reminder`, and `Tracking`) and to all HTTP methods (`GET`, `POST`, `PUT`, `DELETE`). As a result, no API operation can be performed without providing a valid API key.

At the moment, the API key is statically defined for simplicity. In a real-world scenario, API keys could be generated per user and distributed securely during user registration or through an admin-controlled key management system.


---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

ChatGPT has been used to provide a sketch of a plan to facilitate parallel work among the team members. Usually, this create an overhead in deciding the tasks and the sequence to carry out the work. In order to save time, we used ChatGPT to come up with a plan and distribute the workload among participants.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Implemented API Key authentication, JSON Schema validation for all resources, ORM models with relationships, serialization/deserialization, scripts(check_db/seed_db) and Wiki Document Update |Aleem Ud Din|14-16 Hours| 
|Implementing Resources and update the relevant API description and its REST elements|Abdulmomen Ghalkha|5| 
|Restructured the repo to follow a proper project layout, worked on documenting and fixing warning to make sure the linting score passes the requirement, and wrote tests for the project.|Hatem ElKharashy|7| 
|Implemeted converters, caching, tests to validate schemas and resource entrypoints, and updated wiki for converters and caching|Atte Kiviniemi|10| 



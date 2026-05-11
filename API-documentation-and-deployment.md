# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>are going to make the API available for others to use. To that end, they are going to write documentation and deploy the API in a network infrastucture to make it available for others to sue</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Write API documentation</li>
<li>Deploy an API in an infrastucture (either Docker or server)</li>
</ul>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 19 points)</strong>
</summary>

<bloquote>
You can get a maximum of 19 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---


:pencil2: <em>http://72.62.119.73/apidocs/</em>


---

# Web API deployment

**NOTE: This section might have some changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections.




</bloquote>

</details>

---

:pencil2: ![deployment_architecture](https://github.com/user-attachments/assets/b6fcb4c1-2a8b-4096-9f41-92722534fe33)
 

---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---

:pencil2: Tools description

The system follows a layered Web API architecture where a Client interacts with the API through HTTP requests. The API is deployed on a Virtual Machine (VPS) running Ubuntu 24.04 and consists of multiple components that together provide a reliable and production-ready service.

**Client**
The Client represents any Generic Client capable of sending an HTTP Request to the Web API. This includes a Browser, curl, or Postman. The Client interacts with the Resource through a URI and receives a Response containing a Resource Representation in JSON format.

**NGINX (Web Server)**
NGINX acts as the Web Server and Reverse Proxy. It receives incoming HTTP Requests from the Client and forwards them to the WSGI server. It also handles connection management and acts as the public Entry Point of the system. Using a Web Server improves security and performance compared to exposing the application directly.

**Gunicorn (WSGI Server)**
Gunicorn is a WSGI server that runs the Flask App. It implements the Web Server Gateway Interface (WSGI), which allows communication between the Web Server and the Python application. Gunicorn enables parallel processing by running multiple worker processes, improving the performance and scalability of the Web API.

**Flask Application (Web API)**
The Flask App implements the Web API and defines the Resource and Resource Representation returned to Clients. It contains the View Functions that handle Routing and process HTTP Methods such as GET and POST. The application follows the Uniform Interface constraint by exposing Resources via URIs and exchanging JSON representations.

**SQLite Database (SQL Database)**
SQLite is used as the SQL database for persistent data storage. The database stores Resource state in Tables consisting of Rows and Columns. The application interacts with the database through an ORM, which maps Model Classes to database Tables. Primary Keys uniquely identify Rows, and relationships between resources can be represented using Foreign Keys.

**Supervisor (Process Control)**
Supervisor is used as a Daemon process manager that ensures the Gunicorn process remains active. It automatically restarts the WSGI server if it stops, ensuring availability of the Web API without manual intervention.

**Virtualenv (Environment Isolation)**
Virtualenv provides an isolated Environment for Python dependencies. It ensures that required Framework libraries such as Flask and Gunicorn are installed without affecting system-wide packages.

**VPS (Hostinger KVM 2)**
The system is deployed on a Virtual Machine providing CPU, RAM and persistent storage. The VPS hosts all components of the Web API environment and allows the service to be accessible through the internet.

---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or created by AI.</strong>
</bloquote>

</details>

---

:pencil: *Do not need to write anything here. Deploy your API and include all necessary files in the repository*

---

# Use of AI

---

:pencil: ChatGPT was used to improve sentence structure and correct grammatical errors.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Architecture Diagram + Tool Description| Aleem Ud Din| 3 Hours| 
|API Documentation|Abdulmomen Ghalkha|4 Hours| 
|Deployment on a Hostinger KVM|Hatem ElKharashy|5 hours| 
|||| 

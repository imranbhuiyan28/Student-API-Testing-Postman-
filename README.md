\# Student API Testing (Postman)



This project contains a Postman collection for testing a \*\*Student Management API\*\* built with Node.js.  



\## Features

\- CRUD operations testing: GET, POST, PATCH, DELETE  

\- Automated test scripts validating:

&nbsp; - Status codes (200, 201, 204)

&nbsp; - Headers (Content-Type)

&nbsp; - Response times

&nbsp; - Schema and data integrity

\- Runs against local server (`http://localhost:3000`)



\## How to Use

* Clone this repo
* Import `student\_collection.json` into Postman
* Start your local Node.js server:
* &nbsp; ```bash
* npm install
* npm start



Run the collection in Postman or Newman:

* newman run student\_collection.json



Tools Used

* Node.js
* Postman / Newman
* JSON Server (for mock backend)

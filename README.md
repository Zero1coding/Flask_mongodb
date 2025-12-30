# Flask_mongodb
# Flask Assignment – File-Based API & MongoDB Form Submission

This repository contains the solution for **Assignment-3**, implemented using the **Flask web framework**.  
The assignment is divided into **two parts**:

- **Task 1 :** Flask API that reads data from a backend file and returns JSON.
- **Task 2 :** Flask frontend form that stores data in MongoDB Atlas and shows a success message.

---

##  Task 1 : File-Based Flask API


- Create a Flask application
- Create an `/api` route
- Read data from a backend file
- Return the data as a JSON list

---


---

### data.json
Stores backend data in JSON format.

---

### app.py (Task-1)
- Uses Flask framework
- Reads data from `data.json`
- Returns JSON response using `/api` route

---

### Run Command

python app.py

### Task 2 – Flask Form with MongoDB Atlas Integration

This project implements **Task-2** of the assignment using the **Flask web framework** and **MongoDB Atlas**.  
It demonstrates how to collect user input through a frontend form and store the data in a cloud database.

---

- Create a frontend form using HTML
- Accept user input through Flask
- Insert submitted data into MongoDB Atlas
- Display **“Data submitted successfully”** on successful submission
- Display error on the same page if submission fails

---

## app.py
- Handles GET and POST requests
- Connects to MongoDB Atlas using PyMongo
- Inserts form data into MongoDB collection
- Redirects to success page after successful insertion

---

##  form.html
- Collects user **name** and **email**
- Submits data using POST method
- Displays error message if insertion fails

---

##  success.html
- Displays confirmation message:
  **“Data submitted successfully”**

---

## ⚙MongoDB Atlas Configuration
- Free M0 cluster is used
- Database user created with **read/write** permission
- Network access allowed using `0.0.0.0/0`
- Database name: `assignmentDB`
- Collection name: `students`

---

## Install Required Packages
pip install flask pymongo dnspython

---
### Run Command

python app.py
---

# Design Roadmap/Plan

Feature incorporates with PBL project as an additional source of information for students to use, specifically bell scheduled information which many students often don't have memorized. Thus, this fits with the overall theme of DN Nest, as a hub of information for Del Norte students.

## Phase 1 MVP Delivery

Phase 1 will be focused on delivery a webpage that will display to the user the schedule of a manually inputted day, based on a database of bell schedules, as well as additional helpful information such as how much time is left in a period, and how much time until the end of the day.

1. Store a collection of bell schedules in json format on the backend.
2. Receive day of the week/special schedule days from user (JavaScript Axios Request).
3. Return the matching bell schedule information to the frontend (Spring Boot API).
4. Parse the bell schedule json data, and display relevant information as listed in above description to user (JavaScript Data Ops).

## Phase 2 MVP Delivery

Phase 2 will be focused on dynamically determining day of the week, as well as if the day of request is under a special bell schedule by dynamically checking date against the Del Norte Calendar.

1. Receive request from frontend and get current date from request (Java Date/Time).
2. Make a request to the Del Norte Calendar URL, and check if current date is under a special bell schedule (Java HTTP Client).
3. Return the relevant bell schedule to frontend.
4. Parse the bell schedule json data, and display relevant information as listed in above description to user (JavaScript Data Ops).

## Phase 3 Final Delivery

Phase 3 will be focused on making a pleasing and easy to understand user interface, and connecting webpage to the main PBL project.

1. Design frontend to display data to user in table format, and incorporate SASS to add styling to webpage.
2. Connect URL of finished webpage to main PBL page, both on the home page and navbar.
3. Polish and deploy project onto AWS.

# MVC Development Log

DNHS Main: uvm7vigoud9i452s81l8n6u4pk@group.calendar.google.com

PUSD Main: ilvea2g7am13gdvdl15q3qj8ig@group.calendar.google.com

ICS: https://www.google.com/calendar/ical/*****ID*****/public/full.ics
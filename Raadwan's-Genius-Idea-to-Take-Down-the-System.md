# Exam Calendar
Why do teachers all plan their exams on the same day? They don't have to if they use the exam calendar!

## Ideation
I want to create a calendar where teachers can put exam dates and see exams for other classes. I believe that, if they actually know when other classes have tests, they will not plan tests on the same day. Hopefully, this can decrease stress among Del Norte students.

## Usage
Simply input all information to the form located at [dnhsnest.tk/exams](https://dnhsnest.tk/exams) and the exam will show up on the calendar.

![image](https://user-images.githubusercontent.com/39575185/155989451-1cedb20c-e393-48ef-b56a-27757fe377a6.png)

## Phases
> Three weeks, three phases.

> Design, Functionality, Security

### Phase 1 (Week 1) - Design
- Create design
- All visual elements must be complete
- Use Figma to create wireframes and follow our existing design style
- Set up a calendar using [fullcalendar.js](https://fullcalendar.io/) and be able to add/edit/remove events

### Phase 2 (Week 2) - Functionality
- Connect calendar to a database
- Store all events in my own database ([MongoDB](https://www.mongodb.com/))
- Add teacher emails to database

### Final (Week 3) - Security
- Create verification so only teachers can add exam dates
- Probably going to send verification codes to pre-approved teacher emails
- Make sure no bad actors are able to edit the calendar
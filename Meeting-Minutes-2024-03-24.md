**START TIME**: 7:00PM

**END TIME**: 7:36PM

# Attendance
**Members Attending:** Aaliyah, Moyo, Danylo, Jade, Simon, Jordan

**Members absent:** None

# Progress
Since the last meeting we now have:
- input handling as we discussed
- implemented the admin access and features
- adjusted User and Event retrieval methods in Firestore

# Discussion
### Check-ins → looking at solutions for bugs from code updated in the past week, as we’re basically entering the wrapping up stages of the app
     - reassessing what everyone is working on due to midterm schedules
     - improving Firestore performance and fix how events are lagging in the app
          - consider starting for events and attendees
          - look into limiting queries
     - fix some glitches regarding how things are displayed in UI by limiting name lengths and reformatting text boxes
     - reassigning some tasks in the Sprint

### What still needs to be done?
     - status bars for RSVP for event progression and upcoming events
          - need to edit the UI to include separate difference for users are RSVP’d vs are actually checked in
          - how are we going to do sign up and check-in functionality on the front and back end?
               - for now: edit the user class, how things are stored in Firestore, Event class etc.
     - limiting only attendees and not people RSVP’d
          - adding this limit to the Event class
               - set a lower bound, no upper bound
     - make some popups for these errors → Event is full, and Event is deleted

## When are we meeting next?
Tuesday, March 26 2024 @ 17:00 (during the usual scheduled lab time)

## Goals
Everyone is pretty busy with exams and assignments still and the next meeting is very close so we're going to just work on debugging and adding small fixes where we can without strict expectations for now. Stay strong guys!

## Key Takeaways
- Keep updating backlog and Sprints!
- Personal goal for the project to be completed (excluding tests) is still April 4th.
- Try to update the UML as you go please

# Demo Information - updated on March 25, 2024
- it will take place on April 9 and we will present to the entire lab section
- we get 5 minutes to show the core functionality of our app
     - everyone needs to present a portion of the app -> we should set a time to rehearse and decide what we should do
          - we can do a skit or presentation but there should be no audio or video the demo is live and our team and project is the main focus
          - TO DO: make sure the database is populated with useful data so everyone sees how good our app is

# Questions:
- Do we need to make a page citing sources?
- Should we still store old events in Firestore given the lag issues? Should we considering keeping them but in a separate collection?
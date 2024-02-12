Members attending: Daniel, Jordan, Simon, Aaliyah, Jade, Moyo.

Members Absent: None.

## DURATION: 16:40 - 19:10 (2.5 hours)

## GOALS FROM LAST MEETING ##
- Finish UI
- Finish CRC Cards
- Discuss Backlog

## TOPICS FOR THIS MEETING DISCUSSED IN CHAT

1. go over the UI as a team and add/edit everything so it’s final (we don’t have to finish it during the meeting but set the changes/edits straight)
      - how are we going to deal with past events -> old QR codes we can reuse, etc.

2. go over CRC cards and double check everything

3. work on user stories ranking/rating

## ACTUAL MEETING NOTES

### UI
- discussing reusing QR codes and what that means? -> still unclear (see questions)
    - running through the current UI and how it operates
    - how are admins are going to browse images?
       - for now attached them to profiles and the events when viewed as a list but could change (see questions)
    - how do we show milestones?
        - add a tab for organizer view of milestones
    - decided on how home screen actions will be implemented 
        - what screens need the main button bar and which do not
- how are we going to handle counts for attendees going to an event?
    - count each unique device that comes in assuming that we are going to implement device IDs

### CRC CARDS
- resolved user vs admin
    - how to we keep from violating Liskov principles?
    - does user transform? we don’t create an admin the user just becomes an admin
        - user is a superclass and admin extends user, we just use boolean flags to see if admin permissions are enabled
        - removed all separate DBs and classes based on Hindle’s clarifications
- should the user get notified if their profile is removed by the admin?
- added EventList and EventListAdapter

### BACKLOG
- assigned risk levels on backlog via Github
- assigned story points on backlog via Github and Discord
- decided what the halfway checkpoint looks like for the team
    - similar story points for each member
    - assigning milestones for what we are projecting to see for the halfway point

### OTHER COMPLETED TASKS
- emailed Raquib LucidChart and Figma in advance
- backlog has been completed on Github as a team via Discord Call
     - projected user stories for the halfway checkpoint have also been done as a group

### QUESTIONS
- dynamic QR codes
    - upload or generate QR codes in the app
    - how do we implement this into the app? → ask Raquib
    - should we implement notification scheduling for in app announcements?
    - what is our geolocation going to look like?
    - hybrid events? remote events?
- can users still browse other users, not just events? (obviously just without admin permissions)
- should admins be able to browse JUST photos? (see US 04.06.01 As an administrator, I want to be able to browse images.)
- how many separate dialog CRC cards are necessary?

## GOALS FOR NEXT MEETING (Tuesday February 13, 2024)
- clean up UI framework and comment in user stories for cleanliness
     - assuming questions will be answered, the last remaining part of the UI (QR Code Section) should be completed
- finish CRC cards
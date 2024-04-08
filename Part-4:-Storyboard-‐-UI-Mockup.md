## Project Part 4 Storyboard (April 8, 2024)
- as of today, we are looking at the final product and design of the scANDROID app
- the UI follows the same logic and flow as what was proposed in the initial mockups
- below we can note design changes which were implemented to accommodate new user stores (see "Changes")
- otherwise, everything remains true to what was initially promised (see the "The Big Picture")

Link to our [Figma](https://www.figma.com/file/eoaJXY8ZtcCo96lHzEJUai/CMPUT-301-A1?type=design&node-id=0-1&mode=design&t=pLTaO1g9J9x0uhTT-0)

## CHANGES
### Additions

1. EditEventActivity: a SignUps section was added in order to address US 01.10.01 As an organizer, I want to see who is signed up to attend my event.

**EditEventActivity**

<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/4d8686fe-a6a2-4cd7-ad7d-51b85e9715f9" align="center" height="700" >

Part 3
vs
Part 4

<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/5039aaf8-9dc8-4060-8799-4aa9f454f469" align="center" height="700" >
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/d22e56e4-311d-435e-9962-4e2f8b6e06d52" align="center" height="700" >


2. CreateEventActivity: an option to set a limit for the number of attendees has been implemented checkbox text changed to address US 01.11.01 As an organizer, I want to OPTIONALLY limit the number of attendees that can sign up for an event. 

**CreateEventActivity**

<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/ca5eced5-7e9e-41ad-b35d-aec0728d0ee9" align="center" height="700" >

Part 3
vs
Part 4

<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/402ba94e-745b-4533-a551-4d830d9bccef" align="center" height="700" >
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/adfda8e5-4c88-4e9b-b85c-abb91547a73c" align="center" height="700" >

3. Added additional status dots for events: Events used to be "Upcoming" and "Live" but now we have also added "Over" so users can still look at past events

<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/541d1d74-4857-48d3-82e4-907226a2d871" align="center" height="700" >
Part 3 vs Part 4
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/cb473a23-72bb-42d6-ac00-7a2b4a2cb989" align="center" height="700" >

4. CheckInEventActivity: changed "Check In" to "Get Started" because actual check in happens in the app, we felt as though we could avoid confusion for the user

**CheckInEventActivity**

<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/f50554ab-ec48-41ee-b4d2-e961fa83e439" align="center" height="700" >
Part 3 vs Part 4
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/5557b8e9-dd92-4f9d-bc5b-55143b24f11b" align="center" height="700" >

5. EventInfoActivity: changed the checkbox to "I promise to attend this event" to address US 02.07.01

<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/dda02643-4c6c-4f0d-80cb-ec4d8ddd3f77" align="center" height="700" >
Part 3 vs Part 4
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/a414f93c-cc90-4244-b568-2b9de1e69e9f" align="center" height="700" >

### Removals
1. Removal of sorting spinner in BrowseUsersFragment, BrowseEventsFragment, and EventAttendeesActivity due to redundancy since organizers are able to search 
2. Also implemented pagination for ease of navigation and improving database speed

**BrowseUsersFragment**

<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/84dfac2d-b76f-4e56-8cc5-87bef0671ef6" align="center" height="700" >
Part 3 vs Part 4
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/f3f3074d-0eab-41bb-9164-38b4f898c4c7" align="center" height="700" >

**BrowseEventsFragment**

<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/1fc7aa0b-8f30-46a6-a54c-3790201c01e4" align="center" height="700" >
Part 3 vs Part 4
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/8d693205-1ceb-407d-b221-89c9b06d2f14" align="center" height="700" >

**EventAttendeesActivity**

<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/7ce918b7-0028-408b-be99-7ae4abdd5c4b" align="center" height="700" >
Part 3 vs Part 4
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/d63921be-34dc-41c2-9165-338828675e95" align="center" height="700" >

3. Omitted some notice statements: general decision to not give notice for removal of profile pictures and profiles

<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/b2a631bd-72ae-46c9-8413-7b21aeed92ae" align="center" height="700" >
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/4972bff9-c99f-4a11-b4e3-26191e738dbe" align="center" height="700" >

4. Banner notifications were not supported on our emulators so post notifications only show as a swipe down when the phone is open
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/a99152c9-12e2-41ec-bde0-46c64ae11f58" align="center" height="700" >

## THE BIG PICTURE

<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/ac72104f-c5db-4712-9aa1-b92cd3082a2c" align="center" height="700" >

### INITIAL MENU
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/b6600e4f-2d59-4ce0-9699-e25da15eb8fa" align="center" height="700" >

### QR CODE SCANS/RECEIVING NOTIFICATION
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/7c5ecc93-7570-4d96-919e-aa2de709d3f5" align="center" height="700" >

### BROWSE EVENTS AND USERS/ADMIN ACTIVITIES
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/c7dfc424-b6f2-4f8b-b0a6-1345c6a67b2a" align="center" height="700" >

### ORGANIZER'S EVENT ACTIVITIES
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/e98b5895-27b9-499b-9691-deb76ca990d9" align="center" height="700" >

## SCREEN DESCRIPTIONS
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/c83cb5a2-2c0d-4c70-919b-b5d7c3576e97" align="center" height="700" >
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/5c43ba00-854c-4ace-807b-6e0ddadb0567" align="center" height="700" >
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/9030903f-b53f-482e-9098-c8592b6e0645" align="center" height="700" >
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/7734b308-902f-4a66-a725-0a2930eaa113" align="center" height="700" >









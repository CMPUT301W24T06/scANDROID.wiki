## Project Part 4 Storyboard (April 8, 2024)
- as of today, we are looking at the final product and design of the scANDROID app
- the UI follows the same logic and flow as what was proposed in the initial mockups
- below we can note design changes which were implemented to accommodate new user stores (see "Changes")
- otherwise, everything remains true to what was initially promised (see the "The Big Picture")

## Changes
### Additions

1. EditEventActivity: a SignUps section was added in order to address US 01.10.01 As an organizer, I want to see who is signed up to attend my event.

**EditEventActivity**

<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/4d8686fe-a6a2-4cd7-ad7d-51b85e9715f9" align="center" height="700" >

Part 3
vs
Part 4

<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/5039aaf8-9dc8-4060-8799-4aa9f454f469" align="center" height="700" >
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/b2e286ff-a125-4f22-962e-3b9b9b9cc242" align="center" height="700" >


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

3. Omitted some removal statements: general decision to not give notice for removal of profile pictures and profiles

<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/b2a631bd-72ae-46c9-8413-7b21aeed92ae" align="center" height="700" >
<a href="url"><img src="https://github.com/CMPUT301W24T06/scANDROID/assets/122313352/4972bff9-c99f-4a11-b4e3-26191e738dbe" align="center" height="700" >







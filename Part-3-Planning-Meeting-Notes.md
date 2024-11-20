Scrum: is there anything we feel we need to change? anything that did not work within our team during project part 2? anything we want to do for project part 3?
- Wednesday 23rd meeting from 4:00-5:00 each week, in person ideally. lab session will become regular meeting time after the 29th. 

# For part 3, make sure:
- Javadoc documentation and espresso tests for all code you write
	- documentation should include author for all classes and methods, and whether it is complete/functional or not, denote any bugs that are present
- push/pull from GitHub regularly
- look at crystals teams GitHub for similar assignment
- We have addressed the feedback from part 2



# sprints/timeline goals
## Week 1

Sam:
> - Create the myEvents activity:
> 	- display the users entered events, create the array adapter for the users entered events
> 	- button to add/scan an event 

Nischay:
> - Create the myHostedEvents activity: 
> 	- display the users created events, create the array adapter for the users hosted events
> 	- button to create an event and the event edit/create fragments (US.02.01.01, US.02.01.02, US.02.03.01)

Xavier:
> - Create the my Profile activity: 
> 	- facility edit/create fragments (US.02.01.03)
> 	- display/edit profile and their facility information (US.01.02.02) (US.01.02.01, US.01.07.01)


Jin and Apoorv:
> - the menu that allows you to select one of these activities
> - The views and XML files for all the activities


Erin-Marie:
> - Create the UserProfile class 
> - Create the Facility class 
> - Create the Event class 
> - Create the MainActivity
> - notifications class, myNotifications Fragments and its array adapter (US.01.04.01, US.01.04.02)

## Week 2
- Erin-Marie 
> - FireBase integration for events, facilities, users and notifications
> - Create all DB access classes, and the methods required to implement UserStories for the fragments
> - Initialize the FireStore DB class instances in MainActivity to make them available to other activities

- Xavier 
> - input verification for User Profile
> - event create qr code method that makes the qr code and id 
> - QR code data will be the Event ID, which we can use to fetch the event from Firebase
> - EventDB will have method, called setQRCode(String qrCode, String eventID) which will add it to db?


- Sam
> - myEvents activity
> 	- make the qr scanner work (US.01.06.01, US.01.06.02)
> 		- view/join event fragment (US.01.01.01)
> 	- make events selectable so the user can unjoin the event if they want (US.01.01.02)
> 		- or confirm/reject an invitation if chosen (US.01.05.02, US.01.05.02)

- Nischay
> - MyhostedEvents activity
> 	- make the events selectable
> 		- opens fragment to view the list of entrants, or edit the event, or view the list of winners (US.02.02.01, US.02.06.03)

- Jin and Apoorv continue with the UI elements and XML files

- thoroughly comment your code! 

## Week 3 
- Write UI tests for all activities, at least one espresso test per UserStory 

- UML for all classes, each member will add the UML for the classes they were responsible for
> UML needs to be uploaded to gitHub wiki has a png once complete

- Adding the Relative Quality
> - having the Facility have a picture that the owner can upload or edit

- Ensuring that all files have sufficient JavaDoc and documentation
> - should have any bugs/problems mentioned in the class comment
> - should have the author of the class/method
> - should have explanations for what a method does, its parameters and returns, and any problems it has

- Mark any completed UserStories off in the github Issues page

- Jin and Apoorv:
> - updating the storyboard and UI diagrams to reflect any changes

## Pushed to Part 4:
- Erin-Marie: 
> - event class
	- make the event controls that end the lotteries
		- select winners after the lottery end date - US.02.05.02
		- select new winner if someone declines invitation (US.01.05.01, US.02.05.03)
		- send notification to the winners and losers, which will give them the option to accept it (US.01.04.01, US.01.04.02)



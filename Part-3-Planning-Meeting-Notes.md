Scrum: is there anything we feel we need to change? anything that did not work within our team during project part 2? anything we want to do for project part 3?
- Wednesday 23rd meeting from 4:00-5:00 each week, in person ideally. lab session will become regular meeting time after the 29th. 

# For part 3, make sure:
- Javadoc documentation and espresso tests for all code you write
	- documentation should include author for all classes and methods, and whether it is complete/functional or not, denote any bugs that are present
- push/pull from GitHub regularly
- look at crystals teams GitHub for similar assignment




# sprints/timeline goals
## Week 1

	Sam:
		- Home (myEvents) activity:
			- display the events, create the array adapter for the users entered events
			- button to add/scan an event 

	Nischay:
		- myHostedEvents activity: 
			- display the users created events, create the array adapter for the users hosted events
			- button to create an event and the event edit/create fragments (US.02.01.01, US.02.01.02, US.02.03.01)

	Xavier:
		- my Profile activity: 
			- facility edit/create fragments (US.02.01.03)
			- display/edit profile and their facility information (US.01.02.02) (US.01.02.01, US.01.07.01)


	Jin and Apoorv:
		- the menu that allows you to select one of these activities
		- The views and XML files for all the activities


	Erin-Marie:
		- UserProfile class 
		- Facility class 
		- Event class 
		- notifications class, myNotifications activity and its array adapter (US.01.04.01, US.01.04.02)
		- database connectors and controllers

## Week 2
- Erin-Marie - FireBase integration for events, facilities, and users
> - Will give method names for adding to db, that others can use to write their code but they won't be functional yet

- Xavier - input verification for User Profile
> - event create qr code method that makes the qr code and id 
> - QR Code stored as an image?
> - QR code data will be the Event ID, which we can use to fetch the event from Firebase
> - EventDB will have method, called setQRCode(String qrCode, String eventID) which will add it to db?

- Add profile activity to nav bar, so Xavier can test UserProfile

- Sam
> - home activity
> 	- make the qr scanner work (US.01.06.01, US.01.06.02)
> 		- view/join event fragment (US.01.01.01)
> 	- make events selectable so the user can unjoin the event if they want (US.01.01.02)
> 		- or confirm/reject an invitation if chosen (US.01.05.02, US.01.05.02)

- Nischay
> - MyhostedEvents activity
> 	- make the events selectable
> 		- opens fragment to view the list of entrants, or edit the event, or view the list of winners (US.02.02.01, US.02.06.03)

- admin activity
	- none of this matters for the midway point, just make the activity a blank pages that says under construction, or have it not display at all

- Jin and Apoorv just continue with the UI elements 

- thouroughly comment your code! 

##Week 3 
- we need Ui tests for all activities

- event class
	- make the event controls that end the lotteries
		- select winners after the lottery end date - US.02.05.02
		- select new winner if someone declines invitation (US.01.05.01, US.02.05.03)
		- send notification to the winners and losers, which will give them the option to accept it (US.01.04.01, US.01.04.02)

- Unit testing

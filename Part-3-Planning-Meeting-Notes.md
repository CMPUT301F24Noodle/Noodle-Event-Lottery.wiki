Scrum: is there anything we feel we need to change? anything that did not work within our team during project part 2? anything we want to do for project part 3?
- Wednesday 23rd meeting from 4:00-5:00 each week, in person ideally. lab session will become regular meeting time after the 29th. 

# For part 3, make sure:
- Javadoc documentation and espresso tests for all code you write
	- documentation should include author for all classes and methods, and whether it is complete/functional or not, denote any bugs that are present
- push/pull from GitHub regularly
- look at crystals teams GitHub for similar assignment




# sprints/timeline goals
## Week 1
	- skeleton code for the app and its base activities:

		- Home (myEvents) activity: Sam
			- display the events, create the array adapter for the users entered events
			- button to add/scan an event 

		- myHostedEvents activity: Nischay
			- display the users created events, create the array adapter for the users hosted events
			- button to create an event and the event edit/create fragments (US.02.01.01, US.02.01.02, US.02.03.01)

		- my Profile activity: Xavier 
			- facility edit/create fragments (US.02.01.03)
			- display/edit profile and their facility information (US.01.02.02) (US.01.02.01, US.01.07.01)


	Jin and Apoorv
		- myNotifications activity and its array adapter (US.01.04.01, US.01.04.02)
		- the menu that allows you to select one of these activities
		- The views and XML files for all the activities


	Erin-Marie:
		- UserProfile class 
		- Facility class 
		- Event class 
		- notifications class
		- database connectors and controllers

## Week 2
	- home activity
		- make the qr scanner work (US.01.06.01, US.01.06.02)
			- view/join event fragment (US.01.01.01)
		- make events selectable so the user can unjoin the event if they want (US.01.01.02)
			- or confirm/reject an invitation if chosen (US.01.05.02, US.01.05.02)
	- event class
		- make the event controls that end the lotteries
			- select winners after the lottery end date
			- select new winner if someone declines invitation (US.01.05.01, US.02.05.03)
			- send notification to the winners and losers, which will give them the option to accept it (US.01.04.01, US.01.04.02)
	- MyhostedEvents activity
		- make the events selectable
			- opens fragment to view the list of entrants, or edit the event, or view the list of winners (US.02.02.01, US.02.06.03)
	- admin activity
		- none of this matters for the midway point, just make the activity a blank pages that says under construction, or have it not display at all

- i dont know what user story US.02.05.02 means
- Jin and Apoorv do you want to do alot of the UI still? 
	- make alot of the XML files that will dictate the views for fragments, activities and array adapters?
		- others can code the classes, and make it functional, then you can go in and make the UI pretty and balanced?
- Scrum: is there anything we feel we need to change? anything that did not work within our team during project part 2? anything we want to do for project part 3?

# For part 3, make sure:
- Javadoc documentation and espresso tests for all code you write
	- documentation should include author for all classes and methods, and whether it is complete/functional or not, denote any bugs that are present
- push/pull from GitHub regularly
- look at crystals teams GitHub for similar assignment

# sprints/timeline goals
## Week 1
	- skeleton code for the app and its base activities:
		- Home (myEvents) activity
			- display the events
			- button to add/scan an event
		- myHostedEvents activity
			- display the users created events
			- button to create an event
		- my Profile activity
			- display profile information
		- Admin activity
		- the menu that allows you to select one of these

	- UserProfile activity and its edit/create fragments should be done early
	- Facility class and its edit/create fragments should be done early
	- Event activity and its edit/create fragments should be done early
	- MyNotifications activity and its array adapter
	- array adapters for user events, a users organized events, and their views will need to be done early
	- database connectors and controllers

## Week 2
	- home activity
		- make the qr scanner work
			- view/join event fragment
		- make events selectable so the user can unjoin the event if they want
			- or confirm/reject an invitation if chosen
	- event class
		- make the event controls that end the lotteries
			- select winners after the lottery end date
			- send notification to the winners and losers, which will give them the option to accept it
	- MyhostedEvents activity
		- make the events selectable
			- opens fragment to view the list of entrants, or edit the event, or view the list of winners
	- admin activity
		- none of this matters for the midway point, just make the activity a blank pages that says under construction, or have it not display at all

- Jin and Apoorv do you want to do alot of the UI still? 
	- make alot of the XML files that will dictate the views for fragments, activities and array adapters?
		- others can code the classes, and make it functional, then you can go in and make the UI pretty and balanced?
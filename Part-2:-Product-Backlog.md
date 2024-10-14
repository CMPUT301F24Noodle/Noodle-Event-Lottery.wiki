A list of the user stories, with assigned story points and risk levels.

Risk levels are one of low, medium or high.

Story Points use Fibonacci values to more clearly represent the difference between stories.

Below is a potential way of representing each story without the full list. 


### User Stories
| **ID**         | **Story**                                | **Risk Level** | **Story Points** | **Done for half-way checkpoint?** |
|----------------|---------------------------------------------------------------|----------------|------------------|------------------|
| US.01.01.01    | As an entrant, I want to join the waiting list for a specific event                                   | High           | 1                |      yes            |
| US.01.01.02    | As an entrant, I want to leave the waiting list for a specific event                                  | High           | 1                |         yes         |
| US.01.02.01    | As an entrant, I want to provide my personal information such as name, email and optional phone number in the app | Low            | 1                |     yes             |
| US.01.02.02    | As an entrant, I want to update information such as name, email and contact information on my profile  | Low            | 2                |               yes   |
| US.01.03.01    | As an entrant, I want to upload a profile picture for a more personalized experience                   | Low            | 5                |         no         |
| US.01.03.02    | As an entrant, I want to remove profile picture if need be                                             | Low            | 5                |          no        |
| US.01.03.03    | As an entrant, I want my profile picture to be deterministically generated from my profile name if I haven't uploaded a profile image yet | Low            | 21 (image generation)              |                  |
| US.01.04.01    | As an entrant, I want to receive notification when chosen from the waiting list (when I "win" the lottery) | Low            | 5                |        yes          |
| US.01.04.02    | As an entrant, I want to receive notification if not chosen on the app (when I "lose" the lottery)     | Low            | 5                |          yes        |
| US.01.04.03    | As an entrant, I want to opt out of receiving notifications from organizers and admin                 | Low            | 1                |         no         |
| US.01.05.01    | As an entrant, I want another chance to be chosen from the waiting list if a selected user declines    | High           | 5                |  yes                |
| US.01.05.02    | As an entrant, I want to be able to accept the invitation to register/sign up when chosen to participate in an event | High           | 3                |  yes                |
| US.01.05.03    | As an entrant, I want to be able to decline an invitation when chosen to participate in an event       | High           | 3                |             yes     |
| US.01.06.01    | As an entrant, I want to view event details within the app by scanning the promotional QR code         | Medium         | 21               |          yes        |
| US.01.06.02    | As an entrant, I want to be able to sign up for an event by scanning the QR code                       | High         | 21               | yes|
| US.01.07.01    | As an entrant, I want to be identified by my device, so that I don't have to use a username and password | High           | 34               |     yes/maybe?             |
| US.01.08.01    | US 01.08.01 As an entrant, I want to be warned before joining a waiting list that requires geolocation. | Low           | 5               |        no          |


### Organizer Stories
| **ID**         | **Story**                                | **Risk Level** | **Story Points** | **Done for half-way checkpoint?** |
|----------------|---------------------------------------------------------------|----------------|------------------|------------------|
| US.02.01.01    | As an organizer, I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app | High           | 21               |      yes            |
| US.02.01.02    | As an organizer, I want to store hash data of the generated QR code in my database                     | High           | 21               |      no            |
| US.02.01.03    | US 02.01.03 As an organizer, I want to create and manage my facility profile.                        | High           | 13               |      yes            |
| US.02.02.01    | As an organizer, I want to view the list of entrants who joined my event waiting list                  | Medium         | 8                |       yes           |
| US.02.02.02    | As an organizer, I want to see on a map where entrants joined my event waiting list from               | Low            | 34               |      no            |
| US.02.02.03    | As an organizer I want to enable or disable the geolocation requirement for my event.                 | Low            | 3               |     no             |
| US.02.03.01    | As an organizer, I want to OPTIONALLY limit the number of entrants who can join my waiting list        | Low            | 3                |   yes               |
| US.02.04.01    | As an organizer, I want to upload an event poster to provide visual information to entrants            | Medium         | 5                |         no         |
| US.02.04.02    | As an organizer, I want to update an event poster to provide visual information to entrants            | Medium         | 5                |       no           |
| US.02.05.01    | As an organizer, I want to send a notification to chosen entrants to sign up for events                | Low            | 5                |       no           |
| US.02.05.02    | As an organizer, I want to set the system to sample a specified number of attendees to register for the event | Medium         | 3                |   yes               |
| US.02.05.03    | As an organizer, I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation | High           | 3                |  yes                |
| US.02.06.01    | As an organizer, I want to view a list of all chosen entrants who are invited to apply                 | Low            | 3                |       no           |
| US.02.06.02    | As an organizer, I want to see a list of all the cancelled entrants                                    | Low            | 3                |         no         |
| US.02.06.03    | As an organizer, I want to see a final list of entrants who enrolled for the event                     | High           | 3                |      yes            |
| US.02.06.04    | As an organizer, I want to cancel entrants that did not sign up for the event                          | Low            | 3                |         no         |
| US.02.07.01    | As an organizer, I want to send notifications to all entrants on the waiting list                     | Low            | 5                |     no             |
| US.02.07.02    | As an organizer, I want to send notifications to all selected entrants                                | Low            | 5                |          no        |
| US.02.07.03    | As an organizer, I want to send a notification to all cancelled entrants                              | Low            | 5                |        no          |




### Admin Stories
| **ID**         | **Story**                                | **Risk Level** | **Story Points** | **Done for half-way checkpoint?** |
|----------------|---------------------------------------------------------------|----------------|------------------|------------------|
| US.03.01.01    | As an administrator, I want to be able to remove events                                               | Medium         | 2                |no                  |
| US.03.02.01    | As an administrator, I want to be able to remove profiles                                             | Low            | 5                |  no                |
| US.03.03.01    | As an administrator, I want to be able to remove images                                               | Medium         | 2                |    no              |
| US.03.03.02    | As an administrator, I want to be able to remove hashed QR code data                                  | Medium         | 2                |      no            |
| US.03.04.01    | As an administrator, I want to be able to browse events                                               | Low            | 1                |        no          |
| US.03.05.01    | As an administrator, I want to be able to browse profiles                                             | Low            | 1                |          no        |
| US.03.06.01    | As an administrator, I want to be able to browse images                                               | Low            | 1                |            no      |
| US.03.07.01    | As an administrator, I want to remove facilities that violate app policy                              | Medium         | 21 (there's just a lot to also delete/change, like existing events, organizer for that facility, qr code in database, etc...)               |       no           |


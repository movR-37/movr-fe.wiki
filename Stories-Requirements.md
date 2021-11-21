3 Users: Client - Driver - Helper (Mover)
***

**SR-000:** As a Client, I would like to log on to the MovR web app so that I can access my profile.

**SR-001:** As a Client, I would like to book a relocation trip.

**SR-002:** As a Client, I would like to select the type of relocation service I want.

**SR-003:** As a Client, I would like to view a mover’s review before I can confirm a booking.

**SR-004:** As a Client, I would like to be restricted from scheduling multiple bookings at the same time.

**SR-005:** As a Mover, I would like to set and later update my availability so that the system doesn’t always match me with potential clients.

**SR-006:** As a Mover, I would like to be able to view all of my bookings. Past, present, and future.

**SR-007:** As a Mover, I would like to leave reviews for Clients I have bookings with.

**SR-008:** As a Driver, I would like to have to go through an ID check before registering my vehicle.

**SR-009:** As a Mover, I would like to receive a notification if I get matched for a booking.

**SR-010:** As a User, I would like to have the authority to accept or decline a booking request.

**SR-011:** As a User, I would like to have the ability to chat with all parties involved in a booking.

**SR-012:** As a Client, I would like to have the ability to reserve for an external vehicle(e.g. Uhaul).

**SR-013:** As a User, I would like to create an account on the The client intends web app so that I can log on to my account on MovR.

***
SR-000: 

Title: Log on to MovR

Actors: Client(User), System(MovR)

Intention: The client’s intention is to log on to the system 

Precondition: The client has a working internet connection, the client already has a user account, the client has valid credentials.

Main Scenario:
1. Client selects Login
2. Client inputs email and password
3. Client submits credentials
4. The system validates the credentials and accepts the client’s request to log on

Alternatives/Exceptions:


       3: Client inputs invalid credentials
       3a.1: System fails to verify the credentials 
       3a.2: System informs the client about the invalid credentials and requests reinput. (use case resumes from Step 2)
 

Postcondition: The client is able to access their profile user MovR’s services.

***
SR-001:

Title: Book a Mover

Actors: Client(User), Mover

Intention: The client intends to book a mover. 

Precondition: The client has a working internet connection, the client already has a user account and is already logged in, the client interacts with the system directly. 

Main Scenario:
1. Client selects book now option
2. Client inputs starting and ending location
2. Client inputs starting and ending time
2. Client inputs that they need to request for a driver
2. Client requests the system to perform a search according to the input parameters
2. System validates the inputs and displays all valid drivers and sends them a notification for a match
2. Client evaluates the options based on movers’ responses and schedules a trip 
2. System provides the client with the pre-trip summary for the selected booking.
2. Client proceeds to continue the booking.
2. System verifies clients personal information and payment method
2. Client reviews their booking
2. Client reads the system’s Terms and conditions and accepts them by confirming the booking
2. System validates the transaction
2. System informs the client that the booking is done and sends a confirmation to the client as well as the mover

Alternatives/Exceptions:

       3a: Client inputs start time and no end time, use case resumes at step 4
       3b: System determines that the starting time has already passed or the ending time is before the starting time: 
       3b.1: System informs the client about the incorrect time, use case continues at step 3.
       4a: Client inputs that they need to request for a helper, use case resumes at step 5
       6a: System finds no valid drivers that match the parameters: 
       6a.1: System informs the clients, requests new parameters. Use case continues at step 3
       ​​7a: Client doesn’t select a trip: 
      	 7a.1: System times out, use case fails.
       12a: Client doesn’t confirm booking: 
       	12a.1: System times out, use case fails.

Postcondition: Client books trip for the selected parameters.

***
SR-002: As a Client, I would like to select the type of relocation service I want.

Title: Select type of relocation service

Actors: Client, System

Intention: The Client’s intention is to select a specific relocation type 

Precondition: The Client already has a user account, the client interacts with the system directly. 

Main Scenario:

1. Client logs into the MovR webapp
2. Client selects type of relocation service from selection items
2. Client enters scheduling details
2. Client submits selection
2. System validates the request and starts working on the Clients query

Alternatives/Exceptions:

       2a: Client doesn’t select service type:
       2a.1: Client submits selection
       2a.2: System informs the client about the empty field, use case continues at step 2
       5a: System finds no valid movers for specified relocation type: 
       5a.1: System informs the client, requests new parameters. Use case continues at step 3
       ​
Postcondition: Client Selects relocation service type and submits request.

***
SR-003: As a Client, I would like to view a mover’s review before I can confirm a booking.

Title: View Mover’s Review 

Actors: Client, System

Intention: The Client’s intention is to view the mover’s review that they plan to book.

Precondition: The Client already has a user account, the client interacts with the system directly. 

Main Scenario:

1. Client logs onto MovR web-application
1. Client inputs starting and ending location
1. Client inputs starting and ending time
1. Client inputs that they need to request for a mover
1. Client requests the system to perform a search according to the input parameters
1. System validates the inputs and displays all valid drivers, and sends them a notification for a match
1. Client requests to view the average rating of the mover that got matched
1. System provides the client with the mover’s  rating
1. Client confirms booking with the matched mover
1. System acknowledges the confirmation
1. System informs the client that the booking is done and sends a confirmation to the client as well as the mover.

Alternatives/Exceptions:

       3a: Client inputs start time and no end time, use case resumes at step 3
       3b: System determines that the starting time has already passed or the ending time is before the starting time: 
       3b.1: System informs the client about the incorrect time, use case continues at step 3.
       6a: System finds no valid drivers that match the parameters: 
       6a.1: System informs the clients, requests new parameters. Use case continues at step 3
       ​​9a: Client does not confirm booking
       9a.1: System times out, no booking carried out by system.
   

Postcondition: Client completes booking for the selected parameters with the reviewed mover.

***
SR-011: As a User, I would like to have the ability to chat with all parties involved in a booking.

Title: Chat with booking members

Actors: User(Client/Mover), System

Intention: The User’s intention is to chat to the other party members involved in a booking 

Precondition: The User already has an account, The User has already confirmed a booking, The User interacts directly with the System

Main Scenario:

1. User logs into the MovR webapp
1. User selects current booking option
1. System Validates User’s request and prompts the User with details about current booking
1. User selects chat option
1. System Validates User’s request and prompts the User with a chatbox 

Alternatives/Exceptions:

       3a: User request timed out:
       3a.1: System informs the client about the error, use case continues at step 2
             ​
Postcondition: User gets connected to chat room for current booking

***
SR-013: As a User, I would like to create an account on the MovR web app so that I can log on to my account on MovR.

Title: Create an account on MovR

Actors: User(Client/Mover), System(MovR)

Intention: The client’s intention is to create an account system 

Precondition: The client has a working internet connection

Main Scenario:

1. User selects Sign up
1. User inputs their email and a new password
1. User submits credentials
1. System validates the potential credentials and accepts the User’s request to create an account
1. The system stores the credentials with encryption

Alternatives/Exceptions:

       1a: User inputs email/password with wrong format
       1a.1: System informs user and use case resumes from step 1
 

Postcondition: User is able to log on to their newly created credentials and use MovR’s services.

***



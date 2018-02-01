## Exception Paths
|Name|Exception Path|
|----|--------------|
|EP1|1.User does not know/refuses to provide information 
|   |1.1 Researcher submits any values
|   |1.2 After the dance session, researcher cancels the record so that information is not stored
|EP2| 1.User walks away
|   | 1.1 Researcher presses close button to reset to main menu|

## Use Cases
|UC1|   |
|---|---|
|Use case name|Enter user information
|Triggering event|User wants to participate in the happy dance
|Brief description|Allows researcher to enter user information in order to begin the dance session
|Actors|User, Researcher, System
|Preconditions|System must be presenting the main menu
|Postconditions|Dance session will begin
|Input|Researcher enters user's age, gender, and happiness level
|Output|System screen transitions to dance session
|Normal Execution Path|1. User approaches happy dance station
||2. Researcher asks user for age, gender, and happiness level
||3. Researcher enters user's age, gender, and happiness level into the system
||4. Researcher presses play button
|Exception Path|1. EP1
|Test| TDB

|UC1|   |
|---|---|
|Use case name|Enter user information
|Triggering event|User wants to participate in the happy dance
|Brief description|Allows researcher to enter user information in order to begin the dance session
|Actors|User, Researcher, System
|Preconditions|System must be presenting the main menu
|Postconditions|Dance session will begin
|Input|Researcher enters user's age, gender, and happiness level
|Output|System screen transitions to dance session
|Normal Execution Path|1. User approaches happy dance station
||2. Researcher asks user for age, gender, and happiness level
||3. Researcher enters user's age, gender, and happiness level into the system
||4. Researcher presses play button
|Exception Path|1. EP1
|Test| TDB

|UC2|   |
|---|---|
|Use case name|System tracks user poses
|Triggering event|System starts dance session
|Brief description|As the user dances, the system will track how accurately the user's poses are to the presented poses on screen
|Actors|User, System
|Preconditions|System must be presenting the main menu
|Input|User dance moves via kinect
|Output|Match/no match record for each pose on csv file
|Normal Execution Path|1. System presents happy dance on screen
||2. User dances and tries to match the dance poses
||3. System monitors user dance moves via kinect and performs analysis on user joints to determine if user is performing correct pose
||4. System records match/no match for each pose along with overall match percentage on csv file
|Exception Path |1. EP2
|Test| TBD
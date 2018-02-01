## Exception Paths
|Name|Exception Path|
|----|--------------|
|EP1|1.There are no questions found 
|   |1.1 System displays to user “No questions to display”|
|EP2| 1.Server is down
|   | 1.1 System displays to user "Cant connect to server"*|

## Use Cases
|UC1|   |
|---|---|
|Use case name:|Browse questions
|Triggering event:|Actor wants to view question list
|Brief description:|Allows Actor to view a list of questions that have been posted by themselves or other actors
|Actors:|User, Author
|Preconditions:|Server must be available
|Postconditions:|System must display question list
|Input:| User tells system to load questions
Output:|System displays question list on screen, latest/newest by default
Normal Execution Path|1. Actor opens application
||2. System loads list of questions, latest/newest by default
||3. System displays questions, latest/newest by default
Exception Path :|2. EP1
||2. EP2
Test Description| Tests visibility of listview of questions
||Tests adding question adds to listview in UI
Test Source |[MainActivityUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/MainActivityUITest.java) 

UC2||
|-----|----|
Use case name:|View question details
Triggering event:|Actor wants to view details of a question
Brief description:|Allows User to view the details of a question, eg. body text of the question
Actors:|User, Author
Input:|Actor selects a question from the question list
Output:|Displays details of selected question
Normal Execution Path|1. Actor invokes UC1
||2. Actor selects a question to view details
||3. System loads the selected question and the details
||4. System displays all details of selected question
||5. System saves read questions to cache
Exception Path :|3. EP1
||3. EP2
Test| N/A
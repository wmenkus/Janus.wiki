# Technologies
* Java - Programming language designated for the development of application
* Android Studio - IDE for development, emulator for development, handles deployment of application
* Firebase - technology used for handling backend data maintenance
* Anthology REST API - Connects to Blackboard API for integration with Blackboard
* android.graphics Library - Library for GUI of application
* gradle - package manager for application

# Models
![UML class](https://user-images.githubusercontent.com/89285647/195907433-daae9c02-6700-4407-b037-180e55da5704.png)
Our classes are based around the main things our app revolves around: tasks, group chats and a calendar system. Therefore, the majority of classes inherit from these base model classes. We use inheritance here to denote which models are "child" models, and thus will connect up through the app's hierarchy through the back button. The task class will contain the information that each task needs as well as methods to change and retrieve the info. Chat will arrange an array list of different chats each user has and present them in order while also having a method to allow the user to select a chat from that list. The calendar class provides a different viewpoint for the user to visualize their schedule, while letting them switch to next and previous months, and add tasks. Additionally, the means of retrieving saved task and chat information will be handled by the backend via firebase. Keeping track of the state of the current page or user input will be handled by memory. Priority calculation will be done via classes with different priority calculation methods (which haven't been decided yet, thus their absence from the diagram), connected to the classes through the PriorityCalculator interface so that the user may change how they'd like to calculate priority (heavier towards due date, heavier towards user-set weight, etc.).

# Database Schemas
![Database ER diagram (crow's foot)](https://user-images.githubusercontent.com/69927792/195902627-0323b4d4-71a2-41ca-911b-06f2476c56c7.png)

# Database Queries
equalTo- This method in firebase has multiple variations where you user can apply arguments and return the values that are equal. We will use this to find the exact matches to user input such as matching a username and password to an account.

getCurrentUser() - This method will get the currently signed in user. This method will return null if there is no user signed in. 

orderBy Child/Key/Value- This method allows ordering of information by the specified argument.

# Team Responsibilities
* [Ethan Hang](https://github.com/ethannhang) - Development of users class and authentication and calendar view.
* [Walker Menkus](https://github.com/wmenkus) - Development of importing and adding tasks, footer and account settings.
* [O’Darrius Caldwell](https://github.com/ocaldwell1) - Development of chat and subsequent classes
* [Jackie Schellberg](https://github.com/repojackie) - Development of task class, upcoming tasks, and task details, calendar day.

# Release 
Android Studio will be used to compile an executable for our application

# Views
On each page, there will be a footer with four Views:

taskButton: a Button to take the user to the Task List (labeled in the design images as Upcoming Assignments).

calendarButton: a Button to take the user to their Calendar.

chatButton: a Button to take the user to their Chat screen.

(Note that the fourth button, the one with the notification bell shown in the images, has been deprecated from the design)

There will also be a header, with:

profileButton: a Button that takes the user to their Profile page, to make any necessary edits to personal information.

settingsButton: a Button that takes the user to their Settings page.

![](https://user-images.githubusercontent.com/70065191/192173269-8d25574c-e548-489a-b20e-fe946a9ff7ea.png)

taskText: a TextView generated for each Task to be displayed on the Task List.

colorCoder: a small colored shape to indicate priority level next to each TaskText.

addAssignmentButton: a Button that the user will click on to launch the Add Assignment page.

![](https://user-images.githubusercontent.com/70065191/192173316-a559a81c-cd4a-4292-8030-bcab02fe2a89.png)

taskNameText: a TextView that displays the name of the Task being viewed.

taskSourceText: a TextView that displays the source of the Task (in most cases this will be a course number, e.g. CSCE 490).

dueDateText: a TextView that displays the due date of the Task.

priorityText: a TextView that displays the priority of the Task.

notesText: a TextView that displays any notes that the user has given themselves about the Task.

taskLinkButton: a Button that will allow the user to generate a link to a task. This link can be sent to another user to be used in the Import Task screen.

deleteButton: a Button that will take the user back to the parent screen (Calendar Day or Task List) and remove the current task from the database.

editButton: a Button that will take the user to the Edit Task screen.

Note that this button is missing from the image.

![](https://user-images.githubusercontent.com/69927792/192167229-d2216ecd-96ad-4306-b33e-94eea72187bf.PNG)

newAssignmentButton: a Button that launches the New Assignment screen.

importAssignmentButton: a Button that launches the Import Assignment screen.

![](https://user-images.githubusercontent.com/77371324/192189844-69cc251e-1846-44c8-9f65-0d860dd6694b.png)

nameText: a TextView that prompts the user for the name of the Task they wish to add.

nameEditText: an EditText for the user to input the name.

weightText: a TextView that prompts the user for the task weight (to be used in calculating priority).

weightSpinner: a Spinner (drop-down menu) with the different weight options the user can set (0-4).

dueText: a TextView prompting the user to enter the due date of the Task.

dueEditText: an EditText (set to Date) for the user to enter the due date. Note that in the images it is shown as a set of dropdown menus, this design 
has changed.

notificationsText: a TextView asking the user if they'd like to receive notifications about the assignment.

notificationsCheckBox: a CheckBox for use with notificationsText.

notesText: a TextView prompting the user to add notes to the Task.

notesEditText: an EditText for the user to input any notes for the Task.

saveButton: a Button that will return to the Task List page and save the new task to the database.

backButton: a Button that will return the user to the previous page without saving any input information.

![](https://user-images.githubusercontent.com/89285647/193159905-16010f32-60bf-40ef-bbbe-a4b8a8967459.png)

calendarView: a CalendarView that will be overlaid with Tasks.

taskText (?): a small readout of a Task due on a given day on the calendarView.

![](https://user-images.githubusercontent.com/89285647/193159915-372b244b-ea9d-4c03-b851-b36dda8bf79a.png)

taskNameText: a TextView for a Task due on the selected day.

colorCoder: a small colored shape to indicate priority.

taskButton: a Button generated for each task in the list that will link to that Task's details page by clicking on that Task.

addAssignmentButton: a Button that will link to the Add Assignment page.

Note that the Delete Assignment button shown will be on the Assignment Details page instead.

![](https://user-images.githubusercontent.com/69927792/192167424-0ac9cd51-35e2-426c-a47e-0c821dc8afe1.PNG)

findConversationText: a TextView prompting the user to use the search bar to search and find a Chat.

searchEditText: an EditText for the user to input their search terms.

searchButton: a Button that the user will click to search their list of Chats.

chatButton: a Button generated for each Chat that takes you to its respective Chat page.

newConversationButton: a Button that will allow the user to create a new Chat.

![](https://camo.githubusercontent.com/b2ba2b8e1cf9c7a25df30c9561f6ed2f6c63eb3162d9a27bef58441fa482ff84/68747470733a2f2f6d656469612e646973636f72646170702e6e65742f6174746163686d656e74732f313031373139303539353334323633393230382f313032333632323632303139303631373732322f4e6f74696669636174696f6e735f456469742e706e673f77696474683d343830266865696768743d373630)

The functionality shown in this image is now bundled together with the Edit Assignment page, which will have the same Views as the New Assignment page.


## Register

![register_view](https://user-images.githubusercontent.com/89285647/205424859-ce0a1bb8-6af7-465e-a6af-2966a4982214.png)

firstNameEditText: an EditText for the user to input their first name to register

lastNameEditText: an EditText for the user to input their last name to register

emailEditText: an EditText for the user to input their email to register

passwordEditText: an EditText for the user to input their password to register



## Log in

![log_view](https://user-images.githubusercontent.com/89285647/205424920-d1318618-1725-4bfb-a3b4-2cf1054de1d9.png)

emailEditText: an EditText for the user to input their registered email

passwordEditText: an EditText for the user to input their registered password

logInTextView: a clickable text view to sign into the app using email and password

forgotPasswordTextView: a clickable text view to go to the forgot password screen where user will input email.

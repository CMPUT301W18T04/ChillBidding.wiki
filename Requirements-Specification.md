# Use Cases
1. [Task Basics](#task-basics)
2. [Task Details](#task-details)
3. [User Profile](#user-profile)
4. [Searching](#searching)
5. [Task Bidding](#task-bidding)
6. [Task Assigned](#task-assigned)
7. [Task Done](#task-done)
8. [Offline Behavior](#offline-behavior)
9. [Photographs](#photographs)
10. [Geolocation and Maps](#geolocation-and-maps)

# Task Basics

### Use Case:  01.01 (Add task)

US 01.01.01
As a task requester, I want to add a task to my list of tasks, each denoted with a title, brief description, and initial status: requested.

US 01.01.02 (added 2018-02-14)
As a task requester, I want the maximum length of the task title to be 30 characters.

US 01.01.03 (added 2018-02-14)
As a task requester, I want the maximum length of the task description to be at least 300 characters.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task requester |
| **Goal** | Add a task |
| **Trigger** | Task requester has a task they want to add to the list |
| **PreCondition** | Task requester knows title, description and status |
| **PostCondition**| Tasks is added to the list of tasks|
| **Flow** | 1. Task requester indicates that they would like to add a task<br>2.System asks for title, description, and status<br>3.Task requester will enter the details and the system will add a new task | 
| **Exceptions** |1. Task requester does not fill out the mandatory fields<br>1.1 System prompts again for the details<br>1.3 Task requester enters the details and the system saves it<br>2. The length of the title is above 30 characters<br>2.1 Show message requesting the task requester to change the title<br> 3.The length of the task description is more than 300 characters<br>3.1 Show message reminding the maximum characters possible| 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  01.02 (View List of Tasks)

US 01.02.01
As a task requester, I want to view a list of my tasks, with their titles and statuses.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester|
| **Goal** |View a list of tasks|
| **Trigger** |Task requester wants to view a list of the tasks|
| **PreCondition** |Task requester knows his username and password|
| **PostCondition**|The list will be shown|
| **Flow** |1. User opens side menu and selects History<br>2. User goes to History Fragment activity<br>3.User tasks are displayed| 
| **Exceptions** || 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  01.03 (Edit Task)

US 01.03.01
As a task requester, I want to edit the details for any one of my tasks.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task requester |
| **Goal** |Edit one of the tasks|
| **Trigger** |Task requester has a task they need to edit|
| **PreCondition** |The task provider is logged into their account|
| **PostCondition**|The task will be edited|
| **Flow** |1.Task requester clicks on the task they want to edit<br>2.They click on the Edit Task button<br>3.Task requester goes into the Edit Task activity<br>4.Task requester can edit the details | 
| **Exceptions** |1.User deletes the information from a mandatory field<br>1.1 System prompts for details<br> 2.The length of the new title is more than 30 characters<br>2.1 Show message that asks for valid information<br> 3.The length of the description is more than 300 characters<br>3.1 Show message indicating that the description should be less than 300 characters| 
| **Includes**|View List of Tasks|
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  01.04 (Delete task)

US 01.04.01
As a task requester, I want to delete a task of mine.

|  Category |Delete task|   
|---|---|  
| **Participating Actors** |Task requester|
| **Goal** |Delete one of the tasks|
| **Trigger** |1.Task requester wants to delete one of their tasks<br>2.The task is done|
| **PreCondition** |The task requester is signed into their account<br>The task requester has at least one task.|
| **PostCondition**|The task is deleted|
| **Flow** |1. The task requester clicks on the Edit task button<br>2.Task requester goes into an Edit Task activity<br>3.Task requester clicks on the Delete Task button<br>3.The task is deleted| 
| **Exceptions** |1. System is unable to delete the task<br>1.1 Task not deleted, and presents error to task requester| 
| **Includes**|Edit Task|
| **Extends** | |
| **Related Artifacts** |  |

# Task Details

### Use Case:  02.01 (View Task Details)

US 02.01.01
As a task requester or provider, I want to view all the details for a given task, including its title, description, status, and lowest bid so far (if any).

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task requester or provider |
| **Goal** |View the full task details|
| **Trigger** |User wants to view the task details|
| **PreCondition** |There must be a task for the user to view|
| **PostCondition**|A list of the full details for the task is shown in the screen|
| **Flow** |1. User goes into the History Fragment activity<br>2. User clicks on the task they want to view the details of<br>3.User goes to Task Detail activity where they can see the task details| 
| **Exceptions** || 
| **Includes**|View List of Tasks|
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  02.02 (Set Task Status)

US 02.02.01
As a task requester or provider, I want a task to have a status to be one of: requested, bidded, assigned, or done.

Bidded means at least one provider bidded on the task.

|  Category | Description |   
|---|---|  
| **Participating Actors** |Task requester or provider|
| **Goal** |Change the status of the task|
| **Trigger** |1. Work on a task<br> 2.Update the task status|
| **PreCondition** |Know the previous status of the task|
| **PostCondition**|The task status is updated|
| **Flow** |(Status of tasks are automatically set)| 
| **Exceptions** | 2.1 Task is already done<br>2.2 System prompts message that task is already done| 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

# User Profile

### Use Case:  03.01 (Create profile)

US 03.01.01
As a user, I want a profile with a unique username and my contact information.

|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** |Create a profile containing the user's contact information|
| **Trigger** |A user wants to create a unique profile|
| **PreCondition** |User knows the username and contact information they want to set|
| **PostCondition**|The unique profile is created|
| **Flow** |1.User opens the app which goes straight to Login activity<br>2.User clicks on Create account button<br>3.User goes to sign up activity<br>4.User provides their email, username and password<br>5.User clicks the submit button| 
| **Exceptions** |1.The username or email is already taken<br>1.1 System presents error to user<br>1.2 System prompts user to write another username and/or email<br>2.One of the mandatory fields are empty<br>2.1 Show message to remind user to fill the mandatory fields| 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  03.02 (Login)

US 03.02.01
As a user, I want to be able to login with my username and password.

|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** |Login with username and navigate to user homepage|
| **Trigger** |A user wants to login the app|
| **PreCondition** |User knows their username and password|
| **PostCondition**|The user logs in and automatically goes to user homepage|
| **Flow** |1.User opens the app which goes straight to Login activity<br>2.User enters in username and password<br>3.User clicks on Login button<br>4.User homepage is displayed (History Fragment activity)| 
| **Exceptions** |1.The username doesn't exist<br>1.1 System presents error to user<br>1.2 System prompts user to re-enter username and password<br>2.One of the fields is left empty<br>2.1 Show message to remind user to fill the mandatory field<br>3.The password is incorrect<br>3.1 System presents error to user<br>3.2 System prompts user to re-enter password| 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  03.03 (Edit Profile)

US 03.03.01
As a user, I want to edit the contact information in my profile.

|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** |Edit the profile information|
| **Trigger** |User wants to change the profile details|
| **PreCondition** |User is already signed in|
| **PostCondition**|The profile information will be updated|
| **Flow** |1. The user touches the app icon or swipes left<br> 2.The navigation drawer is shown<br>3.User clicks on Settings<br>4.Settings activity is opened<br>5.User can edit old information and/or add new one| 
| **Exceptions** |1. The new information is invalid<br>1.1 System throws error<br>1.2 System shows message requesting the user to provide valid information| 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  03.04 (Retrieve users' information)

US 03.04.01
As a user, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.

|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** |Obtain other users' contact information|
| **Trigger** |User wants to be informed about other users' details|
| **PreCondition** |Username should exist|
| **PostCondition**|The information is shown in the screen|
| **Flow** |1. While in the Task Detail activity user clicks on the username.<br>2.The contact information of the username will be shown in the screen| 
| **Exceptions** || 
| **Includes**|View Task Details|
| **Extends** | |
| **Related Artifacts** |  |

# Searching

### Use Case:  04.01 (Search keyword)

US 04.01.01
As a task provider, I want to specify a set of keywords, and search for all tasks, with status: requested or bidded, whose description contains all the keywords.

|  Category | Description |   
|---|---|  
| **Participating Actors** |Task provider|
| **Goal** |Search for all tasks that contain a set of keywords and whose status is requested or bidded|
| **Trigger** |The task provider wants to find all the requested or bidded tasks that contain a word|
| **PreCondition** |Task provider knows what category to search for|
| **PostCondition**|The tasks will be displayed in the screen|
| **Flow** |1. The user touches the app icon or swipes left<br> 2.The navigation drawer is shown<br>3.User clicks on Search<br>4.Search Fragment is opened<br>5.User types the keyword in the search bar| 
| **Exceptions** |1.There are no results<br>1.1 System displays message indicating that no results were found| 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  04.02 (Search results for tasks)

US 04.02.01
As a task provider, I want search results to show each task with its task requester username, title, status, lowest bid so far (if any).

|  Category | Description |   
|---|---|  
| **Participating Actors** |Task provider, task requester|
| **Goal** |Obtain the details of all the tasks from the result of the search|
| **Trigger** |The task provider wants to see the details of all the tasks from the search|
| **PreCondition** |The search had results|
| **PostCondition**|The results are shown in the screen|
| **Flow** |1.User clicks on the tasks they want to see the details of<br>2.User goes to the Task Detail activity<br>3.User receives the details of the requester username, title, status, and the lowest bid| 
| **Exceptions** |1. There aren't any tasks to show since the search didn't return any results| 
| **Includes**|Search keyword|
| **Extends** | |
| **Related Artifacts** |  |

# Task Bidding

### Use Case:  05.01 (Make a bid)

US 05.01.01
As a task provider, I want to make a bid on a given task with status: requested or bidded, using a monetary amount.

|  Category | Description |   
|---|---|  
| **Participating Actors** |Task provider|
| **Goal** |Make a bid on a task|
| **Trigger** |The tasks provider wants to make a bid, using  a monetary amount|
| **PreCondition** |1.The task provider should know beforehand which task they want to bid on|
| **PostCondition**|The task provider will make a bid|
| **Flow** |1.User clicks on the task they want to bid on<br>2.User goes to Place Bid activity.<br>3.User enters a monetary amount and clicks on Place Bid.| 
| **Exceptions** |1.The price amount entered isn't a valid number<br>1.1 System displays error to user and prompts for a new amount| 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  05.02 (List of bidded tasks)

US 05.02.01
As a task provider, I want to view a list of tasks that I have bidded on, each with its task requester username, title, status, lowest bid so far, and my bid.

|  Category | Description |   
|---|---|  
| **Participating Actors** |Task provider, task requester|
| **Goal** |The task provider will be able to view a list of tasks that they have bidded on, along with the task requester information and the bids made on the task|
| **Trigger** |Task requester wants to view the list of tasks they have bidded on|
| **PreCondition** |Task requester has bidded on tasks|
| **PostCondition**|The list of tasks the task provider has bidded on will be shown in the screen|
| **Flow** |1.User goes to History Fragment activity<br>2.User clicks on Tasks Provided<br>3. A list view of all tasks that the user provided is displayed.| 
| **Exceptions** || 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  05.03 (New Bid Notification)

US 05.03.01
As a task requester, I want to be notified of a bid on my tasks.

|  Category | Description |   
|---|---|  
| **Participating Actors** |Task requester|
| **Goal** |Receive a notification when someone makes a bid on one of the tasks|
| **Trigger** |Task requester wants to know if someone made a bid on their tasks|
| **PreCondition** |The task requester must have posted a task|
| **PostCondition**|The system will send a notification message to the task requester when a new bid is made|
| **Flow** |1.Another user places a bid on the task<br>2.The requester of that task receives a notification| 
| **Exceptions** || 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  05.04 (View Bidded Tasks)

US 05.04.01
As a task requester, I want to view a list of my tasks with status bidded, each having one or more bids.

|  Category |Description|   
|---|---|  
| **Participating Actors** |Task requester|
| **Goal** |Task requester will be able to view a list of their tasks whose status is bidded|
| **Trigger** |The task requester is interested in viewing the list of their tasks whose status is bidded|
| **PreCondition** |The task requester must have posted a task|
| **PostCondition**|The list of tasks with the status bidded will be shown in the screen|
| **Flow** |1.User goes to History Fragment activity<br>2.User clicks on Tasks Posted<br>3.User clicks on drop-down menu and selects Bidded<br>4.A list view of all posted tasks with status bidded is displayed.| 
| **Exceptions** |1.There aren't any tasks with their status bidded so there won't be any results| 
| **Includes**||
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  05.05 (View the Task Bids)

US 05.05.01
As a task requester, I want to view the bids on one of my tasks.

|  Category |Description|   
|---|---|  
| **Participating Actors** |Task requester|
| **Goal** |Be able to view all the bids for one of the tasks|
| **Trigger** |The task requester is interested in viewing the bids that were made for one of their tasks|
| **PreCondition** |The task requester must have a task|
| **PostCondition**|The list of bids will be shown in the screen|
| **Flow** |1.User clicks on a task with the status bidded<br>2.Task details and bid list is displayed| 
| **Exceptions** |1.There aren't any bids made on the task| 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  05.06 (Accept Bid)

US 05.06.01
As a task requester, I want to accept a bid on one of my tasks, setting its status to assigned, and clearing any other bids on that task.

|  Category | Description |   
|---|---|  
| **Participating Actors** |Task requester|
| **Goal** |Be able to accept a bid in a task and set the status to assigned|
| **Trigger** |The task requester is interested in accepting a bid for one of the tasks|
| **PreCondition** |There must be a bid they want to accept|
| **PostCondition**|The bid will be accepted and the status of the task will be set to assigned|
| **Flow** |1.User selects a task with the status bidded<br>2.Details of the task and all bids on the task are displayed<br>3.User selects a bid on the task and clicks Accept Bid<br>4.The bid is accepted and task status is automatically set to assigned<br>5.All other bids on this task are erased and bid list only contains the accepted bid.| 
| **Exceptions** || 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  05.07 (Decline a bid)

US 05.07.01
As a task requester, I want to decline a bid on one of my tasks.

|  Category | Description |   
|---|---|  
| **Participating Actors** |Task requester|
| **Goal** |Decline a bid|
| **Trigger** |The task requester wants to decline a bid|
| **PreCondition** |The task requester must have a task|
| **PostCondition**|The bid will be declined|
| **Flow** |1.User selects a task with the status bidded<br>2.Details of the task and all bids on the task are displayed<br>3.User selects a bid on the task and clicks Decline Bid<br>4.The bid is declined and removed from the bid list of the task| 
| **Exceptions** |1.There are no bids on the task| 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

# Task Assigned

### Use Case:  06.01 (Assigned tasks list)

US 06.01.01
As a task provider, I want to view a list of tasks I am assigned, each task with its task requester username, title, status, and my accepted bid.

|  Category | Description |   
|---|---|  
| **Participating Actors** |Task provider, task requester|
| **Goal** |Task providers will be able to view a list of tasks that they are assigned as well as the task requester's details|
| **Trigger** ||
| **PreCondition** |The task provider must have a task they are assigned to|
| **PostCondition**|The list of tasks will be shown in the screen|
| **Flow** |1.User goes to History Fragment activity<br>2.User clicks on Tasks Provided<br>3.User clicks on drop-down menu and selects assigned<br>4.A list view of all provided tasks with status assigned is displayed.| 
| **Exceptions** || 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  06.02 (View Assigned tasks)

US 06.02.01
As a task requester, I want to view a list of my tasks with status: assigned, each task with its task provider username, title, status, and accepted bid.

|  Category | Description |   
|---|---|  
| **Participating Actors** |Task requester, task provider|
| **Goal** |View assigned tasks |
| **Trigger** |Task requester wants to view the list of assigned tasks|
| **PreCondition** |Task requester has assigned tasks tasks |
| **PostCondition**|The list of tasks the task requester has assigned on will be shown in the screen |
| **Flow** | 1.User goes to History Fragment activity<br>2.User clicks on Tasks Posted<br>3.User clicks on drop-down menu and selects assigned<br>4.A list view of all posted tasks with status assigned is displayed.| 
| **Exceptions** || 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

# Task Done

### Use Case:  07.01 (Set Task Done)

US 07.01.01
As a task requester, I want to set a task with status: assigned to have status: done, when it is completed.

|  Category | Description |   
|---|---|  
| **Participating Actors** |Task requester|
| **Goal** | to set task done |
| **Trigger** | task provider assigns job status as done|
| **PreCondition** |task should be assigned|
| **PostCondition**|Task status completed |
| **Flow** |1.User selects view assigned tasks<br>2. Sets task to done | 
| **Exceptions** || 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  07.02 (Set Task Not Done)

US 07.02.01
As a task requester, I want to set a task with status: assigned to have status: requested, when it is not completed.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task requester|
| **Goal** | to set task not done|
| **Trigger** | task provider assigns job status as not done|
| **PreCondition** |task should be assigned |
| **PostCondition**| task status not completed|
| **Flow** | 1.User selects view assigned tasks<br>2. Sets task to not done | 
| **Exceptions** || 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

# Offline behavior

### Use Case:  08.01 (Offline Task Management)

US 08.01.01
As a task requester, I want to add or edit tasks while off the network, and have these changes synchronized once I regain connectivity.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester |
| **Goal** | Add and edit task while app is not connected to the server. |
| **Trigger** | |
| **PreCondition** | App cannot connect to the server <br> Task requester already have tasks cached on their device |
| **PostCondition**| |
| **Flow** | 1. Task requester goes to edit screen of one of their tasks <br> 2. Task requester makes changes and submit <br> 3. Display message showing app is offline and will be syned next time it's connected to the server | 
| **Exceptions** | 1.1 A message should be displayed to hint no task has been created or cached | 
| **Includes**| |
| **Extends** | Edit Task |
| **Related Artifacts** |  |

# Photographs

### Use Case:  09.01 (Attach Task Image)

US 09.01.01
As a task requester, I want to optionally attach one or more photographs as further viewable details to a task of mine.

US 09.03.01
As a sys admin, I want each photograph to be under 65536 bytes in size.

|  Category | Description |   
|---|---|  
| **Participating Actors** | task requester |
| **Goal** |task requester adds photos to his task|
| **Trigger** |task requester chooses to add photos |
| **PreCondition** | |
| **PostCondition**|System adds photos|
| **Flow** | 1. Task requester clicks on add image in Add Task Activity  <br> 2. Opens Gallery and select a image. <br> 3. task requester selects photos <br> 4. App resizes images to fit 65536 bytes. <br> 5. Submit task and upload image | 
| **Exceptions** | 4.1 If the image cannot be resized to fit 65536 bytes then user will be asked to select a new image.| 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  09.02 (View Attached Task Image)

US 09.02.01
As a task requester or provider, I want to view any attached photograph for a task.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task requester, task provider |
| **Goal** | View the photos Attached for the task |
| **Trigger** | Task requester or task provider chooses to view the photos |
| **PreCondition** | Photos should exist on the page |
| **PostCondition**| Views photos |
| **Flow** | 1. Task requester or task provider chooses to view photos<br> 2. System displays photos| 
| **Exceptions** | 2.1 Photos do not exist <br>2.2 System displays an error| 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  09.03 (Image Size Restriction)


|  Category | Description |   
|---|---|  
| **Participating Actors** | sys admin,task requester |
| **Goal** |Users adds photo to his profile |
| **Trigger** |User chooses to add photo |
| **PreCondition** | Either the user has a few photos or none on his task page|
| **PostCondition**|System updates photo to user's page|
| **Flow** | 1. User chooses to add photo  <br> 2. System prompts user to select photo <br> 3. User selects photo <br> 4. System updates photo to the user's page | 
| **Exceptions** | 2.1 Photo size is greater than 65536 bytes <br>2.2 System displays error message | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

# Geolocation and Maps

### Use Case:  10.01 (Set Geo Location For Task)

US 10.01.01
As a task requester, I want to specify a geo location on a map as further viewable details to a task of mine.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester |
| **Goal** | Specify a geo location for a task |
| **Trigger** | Task Requester wants to add a geo location for task |
| **PreCondition** | Already filled out other task fields |
| **PostCondition**| |
| **Flow** | 1. Click on add geo location when adding a task <br> 2. Pick a location from a map <br> 3. Confirm the location and add to task | 
| **Exceptions** || 
| **Includes**| |
| **Extends** | Add Task |
| **Related Artifacts** |  |

### Use Case:  10.02 (View Task Location)

US 10.02.01
As a task requester or provider, I want to view any geo location for a task, on a map.

|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** | Display geo location for a task |
| **Trigger** | User views a task detail |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | 1. User goes into a task detail screen <br> 2. Display the task with a map | 
| **Exceptions** | 2.1 If task does not have a geo location then no map is displayed | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### Use Case:  10.03 (Nearby Tasks)

US 10.03.01
As a task provider, I want to see a map of all tasks (that have locations), with status: requested or bidded, that are within 5 km of my current location.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Provider |
| **Goal** | Display nearby tasks on a map |
| **Trigger** | Task provider wants to view tasks nearby them |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | 1. Task provider goes to nearby screen <br> 2. Request current location <br> 3. Display nearby tasks on a map | 
| **Exceptions** | 2.1 Show message linked to settings if task provider does not have gps enabled <br> 2.2 Show rational for location permission if user denied location request | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |
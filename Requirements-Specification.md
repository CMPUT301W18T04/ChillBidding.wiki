# Draft Use Cases

[USER SETUP]

A user can be both task poster and provider.
A user has a unique username, password and email (required for registration).
* User can't change username but can change email.
* Only letters and numbers allowed in username, maximum length 20, minimum length 4.
* Need to check if email is valid.

[USER TASKS]

A user can post a new task.
* Task requires a title (maximum 30, minimum 1). Initial task status set as "REQUIRED".
* Optional: Task Description (maximum 500), Photos (one photo < 65536 bytes), Geo-location.
* A user can click on a location of the map to specify the task location.

A user can view/edit/delete his or her posted tasks and provided tasks on separate pages.
* A user can add/edit/delete ONLY requested or bidded tasks offline.

A user can set the status of an assigned task to "DONE" if the task is completed.
A user can set the status of an assigned task to "REQUESTED" if the task is not completed.


[INTERACTIONS WITH OTHER USERS]

A user is able to view other users information as well as the tasks they've posted or provided.

A user is able to SEARCH for tasks that are requested or bidded.
* Any results that contain the search keyword is displayed, in order of date.
* Results only show task title and status. 
* Only able to view description, photos and geo-location attached to a task when the task is clicked on.

A user is able to use the NEARBY function to view all requested/bidded tasks within 5km from a map view.
* The map view automatically displays the task title and status (requested/bidded).
* Only able to view description and photos attached to a task when the task is clicked on.

A user is able to place or remove a bid on any requested or bidded task.
A user is able to receive notifications when someone **places** a bid on their requested/bidded task.
A user is able to accept or delete any bid on their bidded task.
* If bid is accepted, other bids on that task automatically cleared.
* If bid is accepted, it can't be deleted.

# Use Cases
##### Use Case:  Template
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** | |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | 1. First Step <br> 2. Second Step | 
| **Exceptions** | 2.1 Error 1 in step 2<br>2.2 Error 2 in step 2| 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |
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
1. [Task Basics](https://github.com/CMPUT301W18T04/AngryBidding/wiki/Requirements-Specification/#task-basics)
2. [Task Details](https://github.com/CMPUT301W18T04/AngryBidding/wiki/Requirements-Specification/#task-details)
3. [User Profile](https://github.com/CMPUT301W18T04/AngryBidding/wiki/Requirements-Specification/#user-profile)
4. [Searching](https://github.com/CMPUT301W18T04/AngryBidding/wiki/Requirements-Specification/#searching)
5. [Task Bidding](https://github.com/CMPUT301W18T04/AngryBidding/wiki/Requirements-Specification/#task-bidding)
6. [Task Assigned](https://github.com/CMPUT301W18T04/AngryBidding/wiki/Requirements-Specification/#task-assigned)
7. [Task Done](https://github.com/CMPUT301W18T04/AngryBidding/wiki/Requirements-Specification/#task-done)
8. [Offline Behavior](https://github.com/CMPUT301W18T04/AngryBidding/wiki/Requirements-Specification/#offline-behavior)
9. [Photographs](https://github.com/CMPUT301W18T04/AngryBidding/wiki/Requirements-Specification/#photographs)
10. [Geolocation and Maps](https://github.com/CMPUT301W18T04/AngryBidding/wiki/Requirements-Specification/#geolocation-and-maps)

# Task Basics

US 01.01.01
As a task requester, I want to add a task to my tasks, each denoted with a title, brief description, and initial status: requested.

US 01.01.02 (added 2018-02-14)
As a task requester, I want the maximum length of the task title to be at least 30 characters.

US 01.01.03 (added 2018-02-14)
As a task requester, I want the maximum length of the task description to be at least 300 characters.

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

US 01.02.01
As a task requester, I want to view a list of my tasks, with their titles and statuses.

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

US 01.03.01
As a task requester, I want to edit the details for any one of my tasks.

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

US 01.04.01
As a task requester, I want to delete a task of mine.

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

# Task Details

US 02.01.01
As a task requester or provider, I want to view all the details for a given task, including its title, description, status, and lowest bid so far (if any).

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

US 02.02.01
As a task requester or provider, I want a task to have a status to be one of: requested, bidded, assigned, or done.

Bidded means at least one provider bidded on the task.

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

# User Profile

US 03.01.01
As a user, I want a profile with a unique username and my contact information.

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

US 03.02.01
As a user, I want to edit the contact information in my profile.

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

US 03.03.01
As a user, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.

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

# Searching

US 04.01.01
As a task provider, I want to specify a set of keywords, and search for all tasks, with status: requested or bidded, whose description contains all the keywords.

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

US 04.02.01
As a task provider, I want search results to show each task with its task requester username, title, status, lowest bid so far (if any).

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

# Task Bidding

US 05.01.01
As a task provider, I want to make a bid on a given task with status: requested or bidded, using a monetary amount.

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

US 05.02.01 (revised 2018-02-14)
As a task provider, I want to view a list of tasks that I have bidded on, each with its task requester username, title, status, lowest bid so far, and my bid.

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

US 05.03.01
As a task requester, I want to be notified of a bid on my tasks.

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

US 05.04.01
As a task requester, I want to view a list of my tasks with status bidded, each having one or more bids.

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

US 05.05.01
As a task requester, I want to view the bids on one of my tasks.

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

US 05.06.01
As a task requester, I want to accept a bid on one of my tasks, setting its status to assigned, and clearing any other bids on that task.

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

US 05.07.01
As a task requester, I want to decline a bid on one of my tasks.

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

# Task Assigned

US 06.01.01
As a task provider, I want to view a list of tasks I am assigned, each task with its task requester username, title, status, and my accepted bid.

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

US 06.02.01
As a task requester, I want to view a list of my tasks with status: assigned, each task with its task provider username, title, status, and accepted bid.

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

# Task Done

US 07.01.01
As a task requester, I want to set a task with status: assigned to have status: done, when it is completed.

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

US 07.02.01
As a task requester, I want to set a task with status: assigned to have status: requested, when it is not completed.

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

# Offline behavior

US 08.01.01
As a task requester, I want to add or edit tasks while off the network, and have these changes synchronized once I regain connectivity.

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

# Photographs

US 09.01.01
As a task requester, I want to optionally attach one or more photographs as further viewable details to a task of mine.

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

US 09.02.01
As a task requester or provider, I want to view any attached photograph for a task.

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

US 09.03.01
As a sys admin, I want each photograph to be under 65536 bytes in size.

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

# Geolocation and Maps

US 10.01.01
As a task requester, I want to specify a geo location on a map as further viewable details to a task of mine.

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

US 10.02.01
As a task requester or provider, I want to view any geo location for a task, on a map.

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

US 10.03.01
As a task provider, I want to see a map of all tasks (that have locations), with status: requested or bidded, that are within 5 km of my current location.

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
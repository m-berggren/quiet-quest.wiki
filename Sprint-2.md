# SPRINT 2

## Overview

### Objective

**Objective:** Implement MQTT Connection, Establish DBMS, Develop GUI

For the **first milestone** of sprint 2, one aim is to establish full connectivity between hardware and software components, adding the Wio terminal buzzer, the Wio terminal LCD screen, and the Grove Chainable LED to the system. Another aim is to complete all functionalities of the desktop application and establish appropriate data storage in a DBMS (yet to be chosen). 

For the **second milestone** of sprint 2, the goal is to perform user testing and make improvements based on results from those.

### Functional Requirements

The requirements and issues below make up milestones [1.5](https://git.chalmers.se/courses/dit113/2024/group-12/mini-project/-/milestones/2#tab-issues) and [2.0](https://git.chalmers.se/courses/dit113/2024/group-12/mini-project/-/milestones/3).

FR4: The system shall provide different types of visual signals when it is approached ~~and upon task completion.~~ https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/issues/16+ #9+ #43+

FR5: The device shall be able to produce different sounds. https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/issues/4+ https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/issues/7+

FR6: The system shall give visual indication of time progression for Pomodoro-style quests. https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/issues/11+ #55+

FR7: The application shall record statistics about usage and task completion for users to access. https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/issues/23+ #51+ https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/issues/52+

FR8: The application shall allow the creation of user accounts. https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/issues/48+

FR9: The application shall allow users to log in and out of their account. https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/issues/46+ https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/issues/47+

FR10: The application shall be able to play background music. https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/issues/41+

~~FR11: The system shall allow users to customize sensor and application preferences. https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/issues/53+~~

FR12: The system shall display information about an ongoing quest. #59+

### Timeline

* **Start Date:** 2024-04-24
* **End Date:** 2024-05-21

The duration of sprint 2 is **28 days.**

## Version 1.5 Outcome

### Main Challenges

Wanting to apply a **Singleton pattern** for User, Database and Quest objects, we ran into difficulties in how to implement this within the architecture we had in place. This made things tricky especially once we had connected the application to a **database**. This, among other issues, led us to decide that further **refactoring** was needed in addition to what we did before the last release. Refactoring at the same time as new features were in development introduced a number of **bugs**.

### Lessons Learned

We realised the importance of continuous planning and reassessment in agile development to keep us on track.

### Learning Outcomes

#### Database

We set up a database with PostgreSQL, enabling us to store user and quest data locally. Most of us had not previously written SQL statements in combination with Java, this was new and useful for us to get familiar with.

![Screenshot 2024-05-14 at 16.04.15.png](/uploads/39b46ae973863f237c22fe716478c85d/Screenshot_2024-05-14_at_16.04.15.png)_createUser() method in Database class_

#### Docker

We learned how to use a Docker image to set up the PostgreSQL database for us.

![Screenshot_2024-05-14_at_16.05.03.png](/uploads/3d64f5ec200c32a39cfd5c349236b37a/Screenshot_2024-05-14_at_16.05.03.png){width="383" height="390"}

_docker-compose.yml_

#### CI Pipeline for Software Application

We have implemented a CI Pipeline for the Java/JavaFX part of the system.

![Screenshot 2024-05-14 at 16.10.41.png](/uploads/2703be50590363e4ca2bd5174ff27236/Screenshot_2024-05-14_at_16.10.41.png)_View of some merges that have passed or failed going through the pipeline_

[Version 1.5 release](https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/releases/1.5)

## Version 2.0 Outcome

### Main Challenges

During the final week of the project our main challenges had to do with debugging and merging branches. We had a feature branch that was many commits behind the main branch and a lot of effort went into getting it up to date before attempting to merge it, so as not to introduce bugs in the main branch. Due to time constraints, we had to make the decision to scope out some issues rather than add them at the last minute.

### Lessons Learned

To avoid a similar situation in future projects, there are two main adjustments to the process that might be helpful.

* Enforce stricter deadlines for issues and have a plan for what to do when they cannot be met. For example: code in pairs to support a team member through hurdles, or discuss hurdles as a team to find solutions. At the very least, unmet deadlines should be properly addressed so that the status of an issue and reasons for it not being finished are made clear.
* Decide on a deadline for bug fixes, so that the last days of a project do not get burdened with last minute updates to the codebase that may or may not work as intended. It would be better to accept some bugs at the set deadline and document these properly instead of trying to fix them.

### Learning Outcomes

#### Documentation

A lot of editing and adding to the Wiki and README have been done for this release. We have been focused on deciding what topics to include, how much to write on them, and how to structure the contents to make the documentation clear, concise and easy to follow.

[Version 2.0 release](https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/releases/2.0)

# Known Issues

### Issues Out of Scope

#16[ Task completion confirmation](https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/issues/16 "Task completion confirmation"): This issue would have displayed emojis and text messages on the WIO terminal's LCD screen upon task and quest completion, and upon object detection within certain ranges. Although all of the acceptance criteria were met, the [branch](https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/tree/16-task-completion-confirmation?ref_type=heads) corresponding with the issue was far behind the main branch and many bugs were introduced in the process of getting it up to date. A lot of work went into both the feature itself and debugging to get the branch ready to be merged into the main branch. Due to time constraints, it was not possible to fix all the bugs, and we decided not to include the feature in the final product. Since so much effort went into this, we decided to keep the branch alive but unmerged.

#43[ Visual signaling based on quest completion status](https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/issues/43 "Visual signaling based on quest completion status"): This issue would have given the user a visual indication that the system was inactive between quests or during "break" time in a Pomodoro session. Due to time constraints, we decided not to implement this feature.

#53[ Enhance user customization for sensors and preferences](https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/issues/53 "Enhance user customization for sensors and preferences"): This issue would have implemented the option for the user to customize system settings. For example there were plans to make it possible to adjust sensor sensitivity and distance ranges for object detection. Due to time constraints, we decided not to implement this feature.

### Motion Sensor

The Grove Mini PIR Motion Sensor publishes to the MQTT broker, and the application subscribes to these publications. Data on motion detection is displayed on the Quest page in the application and on the WIO terminal's LCD screen. However, the system does not make further use of this data. Since connectivity is already in place, features relating to motion detection should be fairly easy to implement if the project were to continue.
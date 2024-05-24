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
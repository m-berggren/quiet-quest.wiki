## What is Quiet Quest?

Constantly checking one’s phone is a common habit nowadays, leading to frequently disturbed focus and less attention given to the task at hand. Quiet Quest is a system that supports intentional breaks from the phone. The system is made up of two main parts: a desktop application and a box device. The application lets the user enter and keep track of tasks, set pomodoro style intervals, and provides usage statistics. The box device is where the phone is stored. If a task or timer is active when the box is approached, it will emit audio and visual signals to deter the user from collecting their phone. Ideally, the combination of gamified rewards in the app and sensory deterrents from the box is enough incentive for the user to muster the willpower to take a much needed break from their phone.

## Video Summary

![Video Summary](uploads/83ba42afe12fda72494ed819e77cedf6/video_still.png){width="388" height="219"}

The video showcases the the project's motivation and features, and demonstrates how to use the desktop application.

**Watch it here:** https://www.youtube.com/watch?v=V8HVKiQ-VQs

## Example Use Case

_User_ is a university student preparing for an exam and has a list of topics to revise. They have a good plan but are frequently distracted by their mobile phone, making it difficult to focus on studying. _User_ is interested in finding a system that can both support task management and limit access to their mobile phone. They find QuietQuest and decide to try it out.

Setting up the Quiet Quest system requires _user_ to:

* enter their wifi credentials
* connect the Wio Terminal to a power station or power outlet with a USB-C cable
* download the desktop application

_User_ is then ready to go on a Quiet Quest! They create a Quest for each topic to revise, with a description and tasks, used to break down large topics into more manageable chunks. They then tackle one Quest at a time, ticking off tasks while their mobile phone is tucked away inside the box device. When tempted to scroll on their phone in the middle of a quest, the light and sound alerts from the box device are enough to remind _user_ to keep focusing for a while longer. They are also eager to see if they might get a nice badge as reward if they complete their Quests efficiently and without opening the box.

Quiet Quest makes it both easier and more fun for _user_ to focus on studying instead of spending time on their phone. They manage to revise all the planned topics and feel very proud of themselves.

## How To Use

### WIO Terminal

1. Connect to a power source via a USB-C cable.
2. Switch power on (flick button on the left side).

The Wio Terminal's screen lights up and displays labels for WiFi and MQTT connection, and sensors. Once Wifi and MQTT connection is established, confirmation of this will be displayed as well as data from the sensors. This real-time information is also displayed on the Quest Page of the desktop application.

### Box Device

The box device measures the distance to objects directly in front of it using the **Grove Ultrasonic Ranger**. This is used to determine if attempts are made to collect the phone during an ongoing quest. If an object or person is detected within a certain range, the box device will emit various audio and light signals to alert the user that it is not time to open the box yet. Different signals are emitted depending on which of three distances an object is detected at: 0-15 cm, 16-30 cm or 31-50 cm.

If the box is opened during an ongoing quest, the **Grove Light Sensor v1.2** will read a light value over 5 and report this to the system. The interruption will be noted in the ongoing quest's information and the **Grove - Chainable RGB Led v2.0** will shine red.

### Establish WiFi Connection

1. Open _wio/quietquest/src/credentials/credentials.cpp_
2. Enter your WiFi SSID within the quotation marks
3. Enter your WiFi password within the quotation marks
4. Open Arduino IDE
   - Go to File/Open...
   - Open _quiet-quest/wio/quietquest/quietquest.ino_
   - Connect the WIO terminal to your computer with a USB-C cable
   - Verify
   - Upload
5. Now you can switch off the WIO terminal and disconnect it from your computer if you wish to place it further away. If you do, make sure to connect it to another power source.

Repeat these steps if you want to change the WiFi credentials later on. ![Add WiFi credentials](https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/wikis/uploads/d6231aba511e43e4265f4494114de34d/Screenshot_2024-05-16_at_13.08.07.png)

### Restarting & Turning Off the WIO Terminal

Restarting or turning off the WIO Terminal disconnects it from WiFi and the MQTT Broker. To reconnect, go to the Quest page in the application and start a quest.

**Restart:** Flick the power switch towards the right.

**Turn off:** Fully flick the power switch towards the left.

### Desktop Application

1. Open Docker Desktop
2. Run the Quiet Quest application via the terminal:
   - cd into the _app/quietquest_ directory
   - Enter ./gradlew run

   OR Optional running using farJar file
   - cd into the app/quietquest directory
   - Enter ./gradlew fatJar
   - Enter _java -jar build/libs/quietquest-1.0-SNAPSHOT-fat.jar_

For a walkthrough of how to use the application, please watch the video summary in the Wiki.

## Microcontroller & Sensors

The hardware component of the Quiet Quest system consists of a [Wio Terminal](https://wiki.seeedstudio.com/Wio-Terminal-Getting-Started/) and the following sensors from Seeed:

* [Grove Ultrasonic Ranger](https://wiki.seeedstudio.com/Grove-Ultrasonic_Ranger/)
* [Grove Light Sensor v1.2](https://wiki.seeedstudio.com/Grove-Light_Sensor/)
* [Grove Chainable RGB Led v2.0](https://wiki.seeedstudio.com/Grove-Chainable_RGB_LED/)
* [Grove Mini PIR Motion Sensor](https://www.seeedstudio.com/blog/2019/08/03/pir-sensor-introduction-and-how-pir-motion-sensor-works-with-arduino-and-raspberry-pi/)

There are several built-in sensors in the Wio Terminal. The Quiet Quest system makes us of its LCD screen and buzzer/speaker.

## System Design

System The Quiet Quest system is divided in two main subsystems: Wio Terminal together with Grove sensors, and a desktop application. These subsystems are connected via an MQTT broker, using HiveMQ. Communication between the subsystems and the MQTT broker is implemented by using the Publish-Subscribe architectural pattern. ![system_architecture](https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/raw/main/docs/system_architecture_quietquest_2.0.png)

To be able to store user and quest data, we created a local PostgreSQL database. We planned the entities, attributes and relationships as shown in this EER model:

![db_diagram.png](uploads/15d246ee2e403fd6c64aa54280b9cfd5/db_diagram.png)

## Technical Stack and Tools

* Java
* JavaFX
* Gradle
* PostgreSQL
* Arduino C++
* HiveMQ broker
* Docker

# DOCUMENTATION

The Quiet Quest project was done in two sprints, each with its own set of functional requirements. These requirements are broken down into issues, labeled "User story". These are different from non-requirement related issues which are labeled "Developer" or "Bug fixing". Due to time constraints, some issues were labeled "Out of Scope" when the decision was made not to include them in the final product.

[Read more...](https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/wikis/Documentation)

## Functional Requirements

### [Sprint 1](https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/wikis/Documentation#sprint-1)

FR1: The system shall signal to the user when motion and light is detected within a certain distance of the device.

FR2: The device shall be able to display text.

FR3: The application shall allow users to create, edit, complete and delete tasks.

### [Sprint 2](https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/wikis/Documentation#sprint-2)

FR4: The system shall provide different types of visual signals when it is approached ~~and upon task completion~~. _(Part of requirement out of scope)_

FR5: The device shall be able to produce different sounds.

FR6: The system shall give visual indication of time progression for Pomodoro-style quests.

FR7: The application shall record statistics about usage and task completion for users to access.

FR8: The application shall allow the creation of user accounts.

FR9: The application shall allow users to log in and out of their account.

FR10: The application shall be able to play background music.

~~FR11: The system shall allow users to customize sensor and application preferences.~~ (_Out of scope)_

FR12: The system shall display information about an ongoing quest.

# TEAM WORK

To support collaboration on developing the Quiet Quest system, some guidelines were established to help the team work in a consistent manner. [Read more...](https://git.chalmers.se/courses/dit113/2024/group-12/quiet-quest/-/wikis/Team-Work)

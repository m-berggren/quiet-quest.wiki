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
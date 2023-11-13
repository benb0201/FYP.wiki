## WEEK 1 & 2 (25/09/2023)
These weeks were spent finding a project and supervisor. I applied for the first Spring boot project option that I saw, but the project had been assigned to a student already. The project idea was a Weather forecast spring boot application, containerized in docker. I took inspiration from this and proposed a project idea very similar to this to another lecturer.
Joe Duffin is the demonstrator who is now my supervisor and the idea that I am currently doing is a Travel planner spring boot application.
I need to meet up with the original lecturer to get permission to go ahead with my project proposal next week.


## WEEK 3 (09/10/2023)
DAY 1 Monday:
I got permission from the original lecturer. He told me that myself and the student he is supervising can bounce off each other and go to one another for information and help.


Day 2 Wednesday:
I have finally started my project and I am using an old [Spring Boot Tutorial](https://www.youtube.com/watch?v=9SGDpanrc8U&t=3325s) on YouTube to get re-accustomed to the framework.
I have created a User model (object) and a Controller and Service class for it.


Day 3 Thursday:
Today I finished the Spring Boot course that I had started yesterday and used it to kick-start my SpringBoot application. I have decided to call it TravelPal.
* I learned a lot of lessons through the tutorial that will greatly help me with future developments. I learned about dependency injection and the benefits of loosely coupled objects.
* I learned how to implement a database into my SpringBoot application, as well as some psql shell commands.
* I learned how to implement CRUD operations, as well as business logic to go with them.
* I learned about the handiness of Spring Data JPA and how to implement it in a repository interface.
ChatGpt helped me understand a lot of concepts that I didn't initially grasp from the tutorial, like the Optional container object.
It also helped me with figuring out some silly errors that would've otherwise taken me a lot longer to solve. Like the fact that the name "user"(Name of my initial model class and database) would cause me a lot of problems in the future, as "user" is a reserved keyword in Postgres. This led to me changing the database and model names to "client".


Day 4 Friday:
Today with help from ChatGpt, I figured out the next steps that I should take towards the success of this project. Documentation was where I was going to put my mind to today. I created multiple wiki pages for different aspects of my project. 
* I first created an introduction page, to give an overview and to state the goals of the project.
* I created a requirements page to list the functional and non-functional requirements of the project.
* Created a project roadmap and progress tracking page to keep things organized and help me stay motivated.
* A helpful info page was created to jot down aspects of the project that need more research.
I feel like the strides taken today will have a huge impact on this project.


Day 5 Saturday:
Spent a good chunk of today making unit tests for the methods in my ClientService and ClientRepository classes. I used this very helpful [amigoscode testing tutorial](https://youtu.be/Geq60OVyBPg?si=Zj1HULBjM5Bn7oNN) to get kickstarted.


## WEEK 4 (09/10/2023)
Day 6 Monday:
Looked into more entities that I could add to my database. I created a class diagram consisting of the following entities:
* Client
* Itinerary
* Destination
* Review
* Transportation
* Activity
![image](https://github.com/benb0201/fyp/assets/111536131/1136b161-dee2-43ae-b452-d7a49e16af02)

I met up with my supervisor Joe Duffin today to discuss my progress and ask a couple of questions. I asked about scheduling meetings, and he said he was planning on doing individual meetings with each of his students and a group meeting where we could bounce off each other. The individual meetings will take place every Thursday starting this week.
I asked if I could add him to my GitHub repository, and he suggested that I transfer my GitHub repo to GitLab, as the university has all accounts linked to Gitlab, so it would make adding him to it easier. But he told me he'd look into it.


Day 7 Tuesday:
Today I tried adding the entities, Itinerary, and Destination to my spring boot application.
I encountered a roadblock when adding as I thought that in order to add them I had to create corresponding databases for them. I used this helpful [tutorial for adding multiple databases to a spring boot application](https://youtu.be/mIFIb_JE47U?si=QaKRF9PvHpMGXNk1) to help me with this process.
After multiple failed attempts, I realized that it would make more sense to just add the three entities to the one database. So I created a postgres database called travelpal and changed the entity attributes to be linked to each other (in the form of many/one to many/one relationship annotations). After this, the code was running smoothly.

Day 8 Wednesday:
Today I added a Service and Controller class for both Itinerary and Destination.
I created a collection in Insomnia to test my TravelPal API, generating client requests for both the Client and Destination entities.
![image](https://github.com/benb0201/fyp/assets/111536131/1e18c8ae-d0db-49ad-a2a6-f56d161c7155)
I created a class called DestinationList that stores a list of all the destinations and has a method called getDestinations(). This makes handling classes with relationships to it much easier.

Day 9 Thursday:
I had my meeting with Joe Duffin today to discuss my FYP further. He suggested that I start looking into doing a wireframe, user stories, and getting started with my Thesis.
I created the entities for Activity, Review, and Transport, along with a Service and Controller class for Activity.

Day 10 Friday:
I have added a Service and Controller class for both Review and Transport.

Day 11:
Today I started working on a wireframe design for my project using the website [Relume](https://library.relume.io/app/project/356236) as a resource.
It was upon doing this that I realized that a Travel Planner app may be a bit too complex, and I wouldn't have enough time considering I'm not exactly proficient enough at Spring Boot and I'm a beginner at react framework. Because of this, I decided to switch it to just an itinerary planner application. 


## WEEK 5 (24/10/2023)
Day 1:
Today I started working on my react front-end and linking it to my back-end using this [helpful video](https://youtu.be/EHDlebVv6zw?si=U8ZiVNVNqPP3PxDu). I've managed to get somewhat of a decent front-end page for itinerary creation so far but can't quite get it to connect to my back-end endpoints.


## WEEK 6 (30/10/2023)
* Upon doing the react front-end landing page, I realized that I wasn't understanding what was going on with the code. This has inspired me to start building my knowledge and understanding from the roots (HTML, CSS, and JS). I started doing a web development course on the website [Sololearn](https://www.sololearn.com/learn/courses/web-development) to learn HTML and CSS. Sololearn also has a mobile app that I have been using to progress in places like the bus.
![image](https://github.com/benb0201/fyp/assets/111536131/4128805a-c39b-43c7-86a8-082a7dc0479c)

* I've completed the HTML segment of the course and I've decided to start learning JS with an interactive JS course on [Scrimba](https://scrimba.com/learn/learnjavascript), while simultaneously learning CSS with [Sololearn](https://www.sololearn.com/learn/courses/web-development)
![image](https://github.com/benb0201/fyp/assets/111536131/41edcbcf-dca9-4344-9fed-3245924724f3)


## WEEK 7 & 8 (06/10/2023)
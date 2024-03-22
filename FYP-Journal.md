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
* I have completed the Javascript course on Scrimba:
![image](https://github.com/benb0201/fyp/assets/111536131/eb3b50ee-4070-4746-9ce4-0452d85ee81f)
I now have enough information and Javascript knowledge to start learning the React library, which I plan to use to create the front end of my project.

* Had a meeting with my supervisor, where he advised that I start working on my wireframe, and user stories, and get started on my Thesis. This is so that I don't waste too much time learning new material and end up getting lost on my project. He recommended that I do both in tandem.

* I've completed a wireframe for my hero page post and pre-login.
Pre-login:
![image](https://github.com/benb0201/fyp/assets/111536131/038a26a6-73a8-4821-992c-9407cfd3443b)

Post-login:
![image](https://github.com/benb0201/fyp/assets/111536131/957c6b43-f62d-4b50-bdba-445ed6228a2e)

* I have made a small start to my Thesis, by getting the template and filling in my information.

* I have completed the Sololearn CSS course:
![image](https://github.com/benb0201/fyp/assets/111536131/3a1ee670-5d62-4432-9aaf-b2ea4ad38f23)

* A friend of mine let me borrow their React course on Udemy, which is a highly credible source for learning programming languages and libraries.
I am using it to do the React summary and core feature course, which is recommended for people who are shorter on time and just want to know the essentials, to get started with React:
![image](https://github.com/benb0201/fyp/assets/111536131/57c0d8d2-74ef-4d22-a65f-63ea33e52c6e)


## WEEK 9 & 10 (20/10/2023)
* I have completed 16 out of 37 of the course videos and am now taking my supervisor's advice, and starting my frontend (as I have enough knowledge to start). I will start with developing my landing page, as this is the page that I have developed a wireframe for.

* I am using this hour-long React [YouTube Tutorial](https://youtu.be/0Zlmpbh1s6o?si=6E7t48Z5HC28KIN2), to develop a simple, yet modern-looking landing page. I expect to increase my knowledge while also personalizing the page to my liking.

* So far, I have developed a landing page that is simple, and also has good responsiveness, as it can shrink to mobile size and still look good.

Small laptop size:
![image](https://github.com/benb0201/fyp/assets/111536131/5a17e5e6-9750-4eb1-acfe-130d739bec75)

Phone size:

![image](https://github.com/benb0201/fyp/assets/111536131/62a9fabc-acb6-4d79-bfa2-0f3be6c81e2a)

## WEEK 11 & 12 (03/11/2023)
* Meeting with Misha.

* I have developed a Login/SignUp page(s) using this simple but very helpful [YouTube tutorial](https://www.youtube.com/watch?v=8QgQKRcAUvM)
![image](https://github.com/benb0201/fyp/assets/111536131/39bcd209-8004-4b95-9b26-9c8024f3f222)

* After this, I connected the Login/SignUp page(s) to the Landing page, using React Router.
code snippet:
![image](https://github.com/benb0201/fyp/assets/111536131/b027833d-a8ad-46cd-985a-57ed043561ea)

What this does, is that it doesn't send a request to the server to switch web pages on a website, it instead uses the React application to change the page, making it more seamless.
I learned about React Router through this helpful [YouTube playlist](https://www.youtube.com/watch?v=OMQ2QARHPo0&list=PL4cUxeGkcC9iVKmtNuCeIswnQ97in2GGf).

## WEEK 13 & 14 (28/01/2024)
I have started creating a dashboard, where I will have a section for the user to view their itineraries.
I'm currently using samples of what the itinerary would look like, but I now have to create functionality to store actual itineraries from my database there. I also need to figure out how I will allow the user to create a new itinerary.
![image](https://github.com/benb0201/fyp/assets/111536131/63dac6d9-4021-4d62-9cbe-0260e940f076)

I broke down the dashboard code into more sub-components as it was getting confusing to debug. I also got rid of instances where I used multiple div containers inside of containers and just kept it simple.

## WEEK 15 (26/02/2024)
I worked on external documentation for my final year project. I updated my Thesis, making it a page long, after completing most of the introduction segment up until the last two parts of it.
I have scheduled another meeting with Misha.

I have continued work on my udemy react course, and in it I have learned more ways to interact with a modal dialog and how to use it to create new Itinerary.jsx elements from user input. This is what I have on from the tutorial:
![image](https://github.com/benb0201/fyp/assets/111536131/d6a1b1b1-1c5c-4797-bd2d-6199dfbce927)

I have completed Itinerary generation functionality related to the modal dialog:
![image](https://github.com/benb0201/fyp/assets/111536131/07c1a7dc-cc63-405e-a34c-dc295296bb84)
I learned more about useState, conditionals, rendering in new values (itineraries) a long with existing ones, also gained a better understanding of props.

I had a meeting with Misha on Wednesday the 28th, to discuss his progress with dockerizing my project and getting it on the maynooth university servers. He has currently got my front-end being hosted on the servers, but he needs to add a bit of configuration to get it on an environment, so that it can update changes based on commits I send to the mu gitlab repo. He is still trying to figure out how to host my back-end as well. I also sent him some of my api requests through a wiki page that I created on the wiki.

I created an ItineraryService.jsx file to be used as a client to store crud operations to the itinerary entity from my api (used the external library axios to make requests):
![image](https://github.com/benb0201/fyp/assets/111536131/db99b9e3-8976-4ee2-994d-b2d52de39231)

## WEEK 16 (03/03/2024)
I also changed the way my react application stores itinerary data, by giving the user more modals to click through and give more information.
Now my frontend not only saves inputted itinerary data to my database, but also retrieves all the data in my dashboard whenever I refresh the page:
![image](https://github.com/benb0201/fyp/assets/111536131/6c7c7221-3a62-4ba9-9ed2-e291a22e9ef5)

I added List.of(Activity) to the Itinerary model with a @OneToMany relationship. After a while of debugging my spring boot backend I am finally able to get and update itineraries with activities as an attribute:
![image](https://github.com/benb0201/fyp/assets/111536131/e9839e66-f72f-4c38-820e-64bb1e7f43ad)

I added logic to the Login and Register components that sends the user to the Dashboard when they Login/Register successfully. Here is a code snippet:
![image](https://github.com/benb0201/fyp/assets/111536131/505a463a-2657-49b3-8667-1fd364ae0644)

## WEEK 17 (08/03/2024)
I firstly added three new fields to my Itinerary model: "accommodation", "accommodationCost", and "estimatedCost" (using logic to calculate the estimated cost).
I created a GET request for a singular itinerary, based on id.
![image](https://github.com/benb0201/fyp/assets/111536131/cdb61d90-824b-4197-86e7-b2fc293d1c0b)


I integrated the three fields into a new modal dialog for viewing all my itinerary details in my React.js application, also updated the NewItinerary form to include the fields.
![image](https://github.com/benb0201/fyp/assets/111536131/6c2a98a4-5793-4fd7-ab68-bb6ddadb7716)

Made adjustments to the ui:
![image](https://github.com/benb0201/fyp/assets/111536131/e9629f69-2f0c-447f-89ad-670751ee86c8)

Today I incorporated functionality for users to delete and edit an itinerary from their itinerary list. This completes all Itinerary related CRUD operations:
![image](https://github.com/benb0201/fyp/assets/111536131/a68c97e9-a138-4711-8e0d-a26a3ac40808)

I have also started creation of a profile and settings page.

I had a meeting with Misha regarding getting my backend(springboot application) hosted on the servers, and by the end of the meeting, we got it working but needed to alter my code for the correct url. In order for it to be hosted I need to make the url more dynamic by using environmental variables.
After the meeting, I put in a lot of work in getting my cross origin url connected to an environmental variable. This is pivotal in the steps that are required for me to get my website hosted on the Maynooth servers.

## WEEK 18 (20/03/2024)
I have more or less completed the initial development of version 1 of my project (future development will be made after).
I have added my about section and settings section -
About:
![image](https://github.com/benb0201/fyp/assets/111536131/198dad90-57c2-49ff-bddd-4c9d5e5145c7)
Settings:
![image](https://github.com/benb0201/fyp/assets/111536131/b01f67c0-3600-447e-9490-7fee53ed20d1)
I also have fixed the various errors surrounding Routes and users being able to bypass the Login/Registration process and go straight to the dashboard. These issues have been addressed by creating a component called AuthContext that utilizes create and useContext react, and custom Protected Routes that use AuthContext to determine whether a user can go to the dashboard or should be redirected to the login page. This also fixed a bunch of navbar bugs that I was getting, with the Navbar being confused whether it should render pre or post login url's.

Today I added refinements to make the website more mobile responsive.

## Final Week (21/03/2024)
I've now fully patched up my TravelPal application to show users a dashboard unique to that user, and to only display itineraries linked to that user. It also allows users to generate a sample itinerary for them to view and take inspiration from.
![image](https://github.com/benb0201/fyp/assets/111536131/3c267659-390f-43dd-a325-eb72fc79c634)

I've also used a code documentation generator called Doxygen to help me generate code documentation for my backend in the form of a html file that I have now hosted on my github account.

I integrated a link to my code documentation and link to my travelpal survey on the webpage.
## March 26, 2024
**Location:** Virtual

**Time:** 9:00 PM

**Length:** 55 min

**Attendees:** Henry, Ryan, Izan, Frieda, Kenny

### Agenda
* Presentation Topics
* Distribute sections to each person

### Action Items
* Finish off any outstanding enhancements to the application
* Members complete and/or refine their section before next meeting
  * Internal deadline: March 27, 2024 at 7PM

## March 16, 2024
**Location:** Virtual

**Time:** 7:00 PM

**Length:** 20 min

**Attendees:** Henry, Ryan, Izan, Frieda, Kenny, Bighnaraj

### Agenda
Demo of our sprint 3 project release

## March 14, 2024
**Location:** EITC-E2 165

**Time:** 12:45 PM

**Length:** 15 mins

**Attendees:** Henry, Ryan, Izan, Kenny, Frieda

### Agenda
* Next steps

### Discussion
* Load testing (JUnit)
* Look into getting security into CI/CD pipeline
  * GitHub might already have something for that
* Feature refinement

### Action Items
* Henry and Ryan look into security
  * Password and the way we query doesn't use a token - definitely in profile
* Frieda and Kenny on load testing
  * Look into test coverage
  * Consider test coverage on presentation
* Izan will focus on refinements
  * Styling and some QoL
  * Henry has some refines to push
  * Finish what we have first
* If free, look into preparing presentation


## March 11, 2024
**Location:** Virtual

**Time:** 7:10 PM

**Length:** 20 min

**Attendees:** Henry, Ryan, Izan, Kenny

### Agenda
* Current progress
* Issues clean up

### Discussion
* Ryan is very close to finishing core calendar feature.
  * Troubleshooting some API and DB related issues. Kenny and Henry will help troubleshoot issues.
* Kenny is writing tests.
  * Most integration tests done. 
  * Will write Cypress tests tonight.
* Izan finished with the core search feature. Now working on enhancements.
* Henry finished the CD portion and got the docker container uploaded to DockerHub.
  * Host site on Azure.
  * Finished updating architecture
  * Doing code reviews

### Action items
* Finish core features
* Prepare release


## March 10, 2024
**Location:** Virtual

**Time:** 7:00 PM

**Length:** 20 min

**Attendees:** Henry, Ryan, Izan, Frieda

### Agenda
Current progress

### Discussion
* Henry working on CD and got the front end but not the back end
  * Got the profile pictures but needs package updates and don't want to push this close to the deadline
* Ryan pretty close to done
* Frieda also pretty close to done
* Izan search filter made a clear button and filters and implementing logic
* Need 5 core features for sprint 3 deadline so juggle things around?

### Action items
* Finish tasks
* Meet again Monday

## March 7, 2024
**Location:** EITC-E2 165

**Time:** 12:30 PM

**Attendees:** Henry, Ryan, Izan, Frieda, Kenny

### Agenda
Tasks for sprint 3 and current progress

### Discussion
* Consider moving to Azure instead of AWS
* Task prioritization
  * Focus on 4 main epics

### Action items
* Izan working on deploy
* Kenny will work on acceptance tests
* Frieda working on followers
  * Look into editing and deleting recipes if done
* Henry working on user uploaded images
  * Also looking into Azure
* Ryan working on calendar for meal planner

## March 3, 2024
**Location:** Virtual

**Time:** 7:00 PM

**Length:** 26 min

**Attendees:** Henry, Ryan, Izan, Frieda, Bighnaraj

### Agenda
Demo of our sprint 2 project release

## February 26, 2024
**Location:** Virtual

**Time:** 5:30 PM

**Length:** 30 min

**Attendees:** Kenny, Henry, Ryan, Izan, Frieda

### Agenda
Progress on last minute tasks

### Discussion
* Kenny: finishing up acceptance and integration test documentation
* Izan: making sure everything is deployed and connected properly
* Ryan: checking logic for checkbox whether it's truly checked or not since it doesn't render quickly enough
* Frieda: write tests
* Henry: done his tasks
* Everyone is almost done and not stuck
* Ideally everything is done tonight so we can clean it up
* We should help Izan since he has the hardest task
* Clean up sprint 2 backlog

### Action items
* Finish tasks and wrap up the project

## February 25, 2024
**Location:** Virtual

**Time:** 7:00 PM

**Length:** 1 hour

**Attendees:** Kenny, Henry, Ryan, Izan, Frieda

### Agenda
* Project is due on Tuesday at midnight, so what else do we need to do?
* Clean up our backlog

### Discussion
* Kenny and Henry working on documentation
* Ryan and Izan has some MRs
  * Henry is going through all of the MRs
  * Kenny has looked through the navbar one
* Frieda still has to figure out navigation to the recipe pages
  * Functionality wise that's the last thing, move pulling/saving recipes to next sprint
  * That might be able to be added to the recipe card
* Docker and the build - should be able to run one command to build? Where/how do we host it to let the TA play around without needing to run it locally?
  * MERN applications can be hosted on Replit? GitHub Pages? Render?
  * Node server
  * We don't have to worry about the MongoDB database
* We also need testing - acceptance and integration tests?
  * Acceptance test for the search
  * Cypress tests are end-to-end
  * Henry has written ~3 acceptance tests already and 10 are needed per implemented feature
  * We have around 25 unit tests so we still need them for the new features but quantity has been met
* Sequence diagram for each core feature
* Code styling and formatting for our project is inconsistent but this should be fixed with ESLint
* Private/public recipes button is on the create recipe page
* Move/remove tags for searching?

### Action items
* Ryan will write the rest of the unit tests and make a button for public/private
* Henry will do the sequence diagrams and code reviews
* Kenny will finish the rest of the documentation
* Izan will look into hosting our project
* Frieda will finish the recipe page and routing and logic

### Next meeting:
Tomorrow at 5:00 PM

## February 18, 2024
**Location:** Virtual

**Time:** 7:00 PM

**Length:** 35 minutes

**Attendees:** Kenny, Henry, Ryan, Izan, Frieda

### Agenda
* Updates on current progress
* Next steps

### Discussion
* Frieda has been working on the recipe display page
* Kenny has been working on the navigation bar and overall styling
* Izan wrote a script for linting
* Izan will work on the search, filter functions and delegate some tasks to Ryan
  * Adding tags
* TA meeting is after the sprint due date so don't worry about it for now
* Looked at and cleaned sprint 2 issues
  * Assigned all tasks appropriately
* Ryan will work on the profile manager issues
* Frieda and Kenny will work on the followers function
* Things that still need to be done:
  * Docker and CI
  * Private/public recipe option needs to be added
    * Will be on collections page
  * Front end tests
    * Demo from class with recording
    * Make sure it’s displaying things properly
* Provide updates in the discord so we know where everyone is

### Action items
* Everyone finish current tasks
* Izan and Ryan: search filter functions
* Ryan: profile manager issues
* Frieda and Kenny: collections page and followers function

## February 13, 2024
**Location:** In-class

**Time:** 12:20 PM

**Length:** 25 minutes

**Attendees:** Kenny, Henry, Ryan, Izan, Frieda

### Agenda
* Updates on current progress
* Next steps

### Discussion
* Agreeing on a UI design for the front-end pages
* Integrating the API to dynamically generate front-end pages
* The API for the recipe and users was finished, unblocked work
* Got a week so can slow down and focus on other classes temporarily

### Action items
* Continue previous tasks
* Look at how to test and CI
* Izan - wire explore page with back end
* Frieda - continue recipe pages
* Ryan - continue profile pages
* Henry - look at testing
* Kenny - code reviewing

## February 8, 2024
**Location:** In-class

**Time:** 12:20 PM

**Length:** 20 minutes

**Attendees:** Kenny, Henry, Ryan, Izan, Frieda

### Agenda
* Updates on current progress
* Next steps

### Action items
* Finish front end pages before the weekend - Frieda, Izan
* Look at doing database operations - Henry, Kenny
* Test the PRs to make sure they work on our machine - all

## February 6, 2024
**Location:** In-class

**Time:** 12:30 PM

**Length:** 20 minutes

**Attendees:** Kenny, Henry, Ryan, Izan, Frieda

### Agenda
* Plan next steps

### Discussion
* Completed website design action item
* Members will work on a front end page and get it finished by Thursday
* After some pages done, figure out the routing and logic, followed by database

### Action Items
* Kenny - Navbar and Create Recipe page
* Henry - User Login page
* Ryan - User Registration page
* Frieda - Recipe page
* Izan - Home page

## February 1, 2024
**Location:** In-class

**Time:** 12:30 PM

**Length:** 20 minutes

**Attendees:** Kenny, Henry, Ryan, Izan, Frieda

### Agenda
* Plan next steps

### Discussion
* Using Figma to get a mock up of the website design
* Need to do research on the services that AWS has

### Action Item
* Henry, Frieda, Izan work on UI design in Figma
* Kenny, Ryan research on backend and database

## January 28, 2024
**Location:** Virtual

**Time:** 8:00 PM

**Length:** 2 hours 15 min

**Attendees:** Kenny, Henry, Ryan, Izan, Frieda

### Agenda
* Team Name
* App Name
* Finalize action items from last meeting
* Finalize technology and tools
* Coding Standards
* Code review
* File structure
* Create and assigned issues in GitHub

### Discussion
* Decided on BTS and PrepPal
* Use a linter to keep consistent coding standards (ESLint)
* Always create a pull request, even for documentation
* React with an emoji to indicate you’re reviewing a pull request
* Branch names: with task name, hyphens as spaces.
* Try to avoid merge conflicts
  * Don’t hesitate to break up tasks if needed
  * Consistently pull in new changes

### Action Items
* Research technologies
* Confirm hand in requirements

## January 26, 2024
**Location:** Virtual

**Time:** 3:00 PM

**Length:** 25 Minutes

**Attendees:** Kenny, Henry, Ryan, Izan, Bighnaraj (TA)

### Agenda
* Talking about project requirements with TA

### Discussion
* Features sometimes called Epics
* Each feature should contain 5-6 user stories
* User stories should be completed in 24 hours (3 hours per day) or 3 days
* User stories have sub tasks
* Have multiple students working on the same feature at the same time.
* TA suggestion for User form:
  * User profile management
  * Create stories for this
* TA Concerns 
  * Need to use microservices. Do not put everything into one service (one Docker image)
  * 1 container for the database, 1 container for node server, etc.


### Action items
* Prepare presentation for Tuesday
* Move project proposal on to GitHub (Kenny)
* Get Features/Epics, User Stories, and Tasks on to an issue tracker.

## January 23, 2024
**Location:** EITC-E2 165

**Time:** 12:45 PM

**Length:** 10 min

**Attendees:** Kenny, Izan, Henry, Ryan, Frieda

### Agenda
* Distributing tasks

### Action items
* Izan will work on user stories
* Ryan and Henry will work on the design architecture
* Frieda and Kenny will work on the project proposal
* We will accomplish most of it for Thursday

## January 18, 2024
**Location:** EITC-E2 165

**Time:** 12:45 PM

**Length:** 15 min

**Attendees:** Kenny, Izan, Henry, Ryan, Frieda

### Agenda
* Project Topic
* Frameworks
* Meeting date with TA
* Consistent group meeting day

### Project idea
* Decided on recipe/meal planning application

### Consistent meeting day
* Meeting once a week in person, spontaneous meetings online
* Decided to meet after Tuesday/Thursday class, find a room somewhere

### Frameworks and languages
* React.js
* Typescript
* Decide on database along with cloud resource we choose, later (Firebase, Azure, AWS)
* Node.js

### TA meeting
* A time slot after SE2 class time
* Need to check for TA availability

### Action items
* Decide on features more in depth (focus on meal planning?)
* Email TA

## January 16, 2024
**Location:** Virtual

**Time:** 11:25 AM

**Length:** 20 min

**Attendees:** Kenny, Izan, Henry, Ryan, Frieda

### Discussion
- Discussed ideas for the project
- started a brainstorming document for high level features and tasks for different ideas

## January 11, 2024
**Location:** EITC-E2 165

**Time:** 12:40 PM

**Length:** 10 min

**Attendees:** Kenny, Izan, Henry, Ryan, Frieda

### Discussion
- Created group
- Created Discord server
**Overview:**
- [1. Time Management](#1-time-management)
- [2. Research, Concept, and Design](#2-research--concept--and-design)
- [3. Frontend](#3-frontend)
- [4. Backend and Deployment](#4-backend-and-deployment)

# 1. Time Management
Time is always a key factor. At first, the project was more focused on frontend. However, the goal switched more to the backend during the later stages. Especially, implementing the API request via Angular services and setting up Express for Heroku deployment was challenging. Less time should have been spent on the design, looking back at the project (due to focus on development). The remaining time distribution is shown below:

* 10% Research: interviews, online research, project goals
* 5% Concept: information architecture, style guide, logo
* 15% Design: Figma design mockup
* 35% Frontend: API request via Angular services, search page features, responsiveness of the components, and pie charts (minor: overall styling, login page)
* 35% Backend: setting up Express for Heroku deployment, using a proxy for rewriting the path for GitHub API

# 2. Research, Concept, and Design
* It was very insightful to conduct user interviews
* However, due to being a single person project, the effort was quite high 
* Also, the design mockup should have been made with a lower fidelity tool such as Balsamiq (much time spent on picture perfect design, which could have been done directly while coding)

# 3. Frontend
* Implementing services for making HTTP requests to the GitHub API was most interesting to learn (quite challenging due to relatively new to the project creator)
* Understanding better REST APIs (GitHub REST API v3)
* Directives: components, structural directives, attribute directives
* TypeScript (e.g. classes, interfaces): learning how to use them properly combined with json objects from the API get requests
* CSS: MDBoostrap was great for small styling tasks but larger ones needed to be created often from scratch
* Building responsive and nice looking charts with ng2-charts

# 4. Backend and Deployment
* Setting up Express for Heroku deployment (several issues and partially lacking documentation)
* Using a proxy for rewriting the path for GitHub API (GitHub request were not let through by the Express backend without the rewrite)
* Hiding API keys by injecting them directly via Heroku configuration variables
* The Heroku deployment solution was much easier than the Netilfy solution, which was unexpected (tried Netlify before)
* One issue with Heroku is that it needs to load a little after each new access

# 5. Professor Feedback
* subscribing is mostly not necessary: only to sometimes for components, but pretty much never for Observables inside services (https://medium.com/angular-in-depth/when-to-subscribe-a83332ae053)
* add ticket number to commits if working alone on a project
* let users set their own client it and secret using an input field
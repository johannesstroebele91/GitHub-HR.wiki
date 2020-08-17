An overview of the GitHub HR web application is given. The website can can be visited by using the test username (test@gmail.com) and password (password): **https://github-hr.herokuapp.com/**

**Overview**
- [1. General](#1-general)
- [2. Frontend](#2-frontend)
  * [2.1. Login Page](#21-login-page)
  * [2.2 User Search Page](#22-user-search-page)
- [3. Backend](#3-backend)
- [4. Deployment](#4-deployment)

# 1. General
The code for this web application was developed, versioned, and managed using Git. A GitHub repository was used for storing the application code online. The development server can run using `ng serve` and navigating to `http://localhost:4040/`. The app will automatically reload if you change any of the source files. 

**This is a quick overview of the files:**

* dist: the compiled code/libraries meant for production
* node_modules: libraries and dependencies for packages, used by Node package manager
* src: files to build and develop the project (original source files), before being
compiled into fewer files to dist/ directory
  * components: e. g. login and search
  * assets: e.g. logo, avatar picture
  * environments: environment for production
  * models: interfaces for the user, repository, and login-credentials
  * services: for making GitHub REST API calls 
and exams (hide and show certain elements)
  * pages: includes all the application HTML pages
  * stylesheets: styling of the application
  * main.ts: bootstraps the application (it loads everything and controls the startup of the application)
  * index.thml: starting point of the application
(JavaScript code for inserting reusable components, login functionality,
working links due to different routing with Express)
* .gitignore: text file that tells Git which files or folders to ignore in a project
* angular.json: provides workspace-wide and project-specific configuration defaults for build and development tools provided by the Angular CLI
* package.json: provides metadata of the project as well as handles the
dependency management with Node package manager
* proxy.conf.json: used for setting up proxy for API requests
* server.js: main configuration file for the Express application to handle actions
such as the HTTP server, proxying API requests, routing, and serving of static files

# 2. Frontend
The web application was developed based on the Angular framework. Libaries such as MDBootstrap and ng2-charts were used for several features. The final design looks different than the design mockup due to features being out of time scope, coding limitations, and improvements that were made on the go. 

## 2.1. Login Page
![image](https://user-images.githubusercontent.com/33202527/90344418-daed2400-e019-11ea-9eab-83d6c4fe26bd.png)

* User can log into the page by inserting their credentials and clicking on sign in (a function checks the inserted credentials for correctness)
* Currently, only the user (email: test@gmail.com, password: password) exists for testing purposes
* Several features for a better user experience (registration, remember me, social login, forgot password) were only mocked due to being out of time scope

## 2.2 User Search Page
![image](https://user-images.githubusercontent.com/33202527/90344508-bd6c8a00-e01a-11ea-8aec-43cf4e359f88.png)

* At first, the user is given an overview of the last searches (only mocked due to out of time scope)
* After searching for a name (via input or the last searches), the user is directed to the "Overall Tab"
* There, the user can reach three subpages via a tab navigation
* The comparison of users was skipped to due to shifting the project's scope to the deployment of the application
* Lastly, the user can visit the GitHub profile via the blue button "Visit GitHub Profile"

### 2.2.1 Overall Tab
![image](https://user-images.githubusercontent.com/33202527/90344410-d294e900-e019-11ea-8ed9-e878ec8c4bc7.png)

* Shows the overall information of the GitHub user (e. g. current company, website, and number of repositories)
* The GitHub user is filled with data by making an API get request via the function getUserData() located in the "users.service.ts"

### 2.2.2 Repository Tab
![image](https://user-images.githubusercontent.com/33202527/90344404-c01aaf80-e019-11ea-9c90-dc58090b0031.png)

* Shows the repositories of the user
* The GitHub user's repositories are filled with data by making an API get request via the function getUserReposData() located in the "users.service.ts"
* Is currently capped at 100 repositories due to GitHub API's limitations
* Shows the used coding languages with their size for each repository
* The coding languages were requested using the "getUserRepoLanguagesData()" in the "users.service.ts" 

### 2.2.3 Analysis Tab
![image](https://user-images.githubusercontent.com/33202527/90344400-b5601a80-e019-11ea-8eb4-3adf08698ece.png)
* Shows the following charts for giving a better insight into the overall skills of the GitHub user
* ng2-charts was used for creating the responsive pie charts
* The charts show the following information:
   * Most used languages per repository
   * Most stared repositories
   * Largest repositories
   * Most forked repositories

# 3. Backend 
The Express backend was configured using the server.js file. The necessary “requires” were added. For example, the “require express” imports the Express framework. The “require path” is a core Node module for working with and handling paths of the application.

Afterwards, dotenv was used to load API keys into the environmental variables via a get request to the "/env" endpoint. This enables to hide the client id and client secret for the GitHub API requests. The environmental variables were set in Heroku and therefore did not need to be uploaded to the repository.

Then, a proxy was used for rewriting the path for GitHub API. For example, "localhost:8080/githubapi/users/octocat" becomes "https://api.github.com/users/octocat". In the service users.service.ts, the endpoint was used for requesting the user, repository, and coding languages per repository from the GitHub API.  The enpoint for this request is "/githubapi/".

The “app.use” tells the app to use the provided parameters. These can be a function or a path and a function. "express.static('./dist/githubuser-dashboard')" tells the server to serve the static files in the dist directory after building the project.

The port was set via "app.listen". "process.env.PORT || 8080" was used so either Heroku can set the port or the port 8080 is used if the backend is started via "node server.js". The Angular application can be serverd without the backend using the standard command "ng serve". 

# 4. Deployment
The Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory. Use the `--prod` flag for a production build.
* Production: after building the project, the Express application can be started via `node server.js`
* Deployment: automatically via the Heroku continuous integration

Heroku is used for the deployment of the Node.js application, as stated in the wiki before. First, the Heroku app needed to be connected with GitHub repository. This enables Heroku to automatically build and release if new changes are pushed to the GitHub master branch. Second, the application was deployed on the Linux containers of Heroku. Lastly, the web application will be accessible via the Internet, if the build was successful.

Apart from that, the environment-specific configuration variables were set directly in Heroku for hiding the client id and client secret. The GitHub requests function also without the client id and client secret. However, people who clone the repository are strongly adviced to apply for their own authentication keys and insert them into the "users.service.ts" (comments were inserted for easier adjustments).

**Resources:**

* https://devcenter.heroku.com/articles/config-vars#view-current-config-var-values
* https://devcenter.heroku.com/articles/getting-started-with-nodejs
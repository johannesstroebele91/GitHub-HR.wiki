There are several next steps and potential improvements that could be made to the current web application.

**Overview**
- [1. Frontend](#1-frontend)
  * [1.1. Login Page](#11-login-page)
  * [1.2. Search Page](#12-search-page)
- [2. Backend](#2-backend)

# 1. Frontend
## 1.1. Login Page
* Implement user registration and login (https://jasonwatmore.com/post/2019/06/10/angular-8-user-registration-and-login-example-tutorial)
* Implement social login via GitHub, ...
* Add "remember me" feature so user can login faster after leaving the website
* Implement forgot password to give users the possibility to restore their passwords

## 1.2. Search Page
* Add feature to compare one GitHub user with others (e. g. with charts and tables)
* Implement display of "real" last searches of the user
* Improve the styling and responsiveness
* Create more and better visualizations to give even deeper insights using ng2-charts
* Use optimal data visualization methods for each context (e. g. line charts for timely coding progress of the user) 
* Show coding activity of user 
* Implement search for specific coding language by all users (filters would be great)
* Request more than 100 repos per user (standard limit is set to 100)
* Implement GitHub API requests via GraphQL to reach request limit slower (very much necessary for requesting more than 100 repos)
* Replace normal search form with FormBuilder (https://coryrylan.com/blog/angular-form-builder-and-validation-management)
* Use RxJS for dealing with more than one event or asynchronous computation see [RxJS library](https://angular.io/guide/rx-library)

# 2. Backend
* Completely hide the client id and client secret in production ("/env" endpoint can be exposed)
* Create reverse proxy for faster and smoother flow of traffic between clients and servers (e.g. https://unit.nginx.org/howto/express/)
* Setup database for registered users and connect it to the application
* Implement testing with e. g. [Karma and Jasmine](https://angular.io/guide/testing)

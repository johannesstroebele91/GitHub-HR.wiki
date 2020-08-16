An overview of the GitHub HR web application is given. The final design looks different than the design mockup due to features being out of time scope, coding limitations, and improvements that were made on the go. The website can can be visited here by using the test username (test@gmail.com) and password (password):

https://github-hr.herokuapp.com/

# 1. Login Page
![image](https://user-images.githubusercontent.com/33202527/90344418-daed2400-e019-11ea-9eab-83d6c4fe26bd.png)

* User can log into the page by inserting their credentials and clicking on sign in
* Currently, only the user (email: test@gmail.com, password: password) exists for testing purposes
* Serveral features for a better user experience (registration, remember me, social login, forgot password) were only mocked due to being out of time scope

# 2. User Search Page
![image](https://user-images.githubusercontent.com/33202527/90344508-bd6c8a00-e01a-11ea-8aec-43cf4e359f88.png)

* At first, the user is given an overview of the last searches (only mocked due to out of time scope)
* After searching for a name (via input or the last searches), the user is directed to the "Overall Tab"
* There, the user can reach three subpages via a tab navigation
* The comparison of users was skipped to due to shifting the project's scope to the deployment of the application
* Lastly, the user can visit the GitHub profile via the blue button "Visit GitHub Profile"

# 2.1. Overall Tab
![image](https://user-images.githubusercontent.com/33202527/90344410-d294e900-e019-11ea-8ed9-e878ec8c4bc7.png)

* Shows the overall information of the GitHub user (e. g. current company, website, and number of repositories). 

# 2.2. Repository Tab
![image](https://user-images.githubusercontent.com/33202527/90344404-c01aaf80-e019-11ea-9c90-dc58090b0031.png)

* Shows the repositories of the user
* Is currently capped at 100 repositories due to GitHub API's limitations
* Shows the used coding languages with their size for each repository

# 2.3. Analysis Tab
![image](https://user-images.githubusercontent.com/33202527/90344400-b5601a80-e019-11ea-8eb4-3adf08698ece.png)
* Shows the following charts for giving a better insight into the overall skills of the GitHub user: 
   * Most used languages per repository
   * Most stared repositories
   * Largest repositories
   * Most forked repositories

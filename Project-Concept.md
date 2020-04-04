**Table of Contents**
1. Project Goal 
2. Pratical Application
3. Target Group

# 1. Project Goal
## 1.1. Understanding Big Data
- Challenge: it is difficult for people to understand vast amount of data, so called _Big Data_
- Solution: use data visualizations to draw insights from big data more easily
***
Resource: [What Does Big Data Look Like? Visualization Is Key for Humans](https://www.wired.com/insights/2014/01/big-data-look-like-visualization-key-humans/)
## 1.2. Changing Data
- Challenge: it is also problematic, that data changes nearly every day
- Solution: the data needs to be dynamically updated to remain meaningful to the users
***
Resource: [What Does Big Data Look Like? Visualization Is Key for Humans](https://www.wired.com/insights/2014/01/big-data-look-like-visualization-key-humans/)
## 1.3. Different Visualization Needed
- Challenge: different visualization are needed for each purpose, type of data (e.g. numbers, strings, objects), and amount of data
- Solution: provide the right visualization
***
Resource: [Visual Vocabulary](https://github.com/ft-interactive/chart-doctor/blob/master/visual-vocabulary/Visual-vocabulary.pdf)
# 2. Practical Application
- Relevance: Software development job applicants often send a link to their GitHub account to show their portfolio to showcase their development knowledge. The [eight interviews](https://github.com/johannesstroebele91/GitHubUser-Dashboard/wiki/Interviews) suggest that Human Resources face problems using the vast amount of user data on the GitHub profile for screening job applicants.   
- Solution: Support human resources during the screening process by visualizing the user data from GitHub on a dashboard in an easy to understand manner.
***
Ressource:
* [Eight interviews](https://github.com/johannesstroebele91/GitHubUser-Dashboard/wiki/Interviews)
* [Online research - TODO: add link](a)

# 3. Target Group
The [eight interviews](https://github.com/johannesstroebele91/GitHubUser-Dashboard/wiki/Interviews) revealed that human resources and the development team are main target group for the GitHub user dashboard. The job applicants that apply at the company and sent their portfolio are the sub target group:
1. Respective development team the job applicant wants to work for: decide between the preselected job applicants from the human resources team and are the only ones that can verify the technical knowledge via the GitHub user data
2. Human resources: preselect the job applicants for the development team (need to screen many applicants which is why visualzing the GitHub user data in an non-technical way is important to them)
3. GitHub users: search for other users to work with and try to present their technical qualifications in a positive and clear way

# 4. User Needs
The GitHub user dashboard should satisfy mainly the needs of the main target group. These could be the following ones:
## Usefulness
* screening the basic profile information (e.g. number of repositories, number of followers, pinned repositories, profile picture, website) (7 interview mentions) 
* Comparing two or more job applicants via the profile is _difficult on average_ (7 interview mentions) 
* The profile is used for screening job applicants on _a monthly basis on average_ (7 interview mentions)
* Finding out if the job applicant has the necessary technical qualifications is _moderately easy on average_ (7 interview mentions) 
* Finding out if the job applicant is actively coding on the profile is _easy on average_ (7 interview mentions)
* Activity of the user during the last couple of months (e.g. does the user only code right before the job application or also before?) (6 interview mentions)
* Overview of coding languages across all GitHub repositories and organizations with their respective number of bytes written (not only per repository) (visualization with a pie chart) (5 interview mentions)
* viewing how much each user contributed during the last year via the contribution diagram (5 interview mentions)
* clicking through every repository of the GitHub user to find out which coding languages they know and how good they are with them (4 interview mentions)
* Searching for coding languages across all repositories (2 interview mentions)  
* Showing a rating for the code quality (e.g. based on a linter analysis or other methods) (1 interview mentions)
* External information needed: Filter for a certain job position based on coding languages (backend, frontend, ...) (1 interview mentions)
* Showing how well the version control is used (e.g. branches, number of commits, ...) (1 interview mentions)
* Show organisations in more details (e.g. name, languages used in my commits to the organization, amount of contributions) (1 interview mentions)
* Show the most stared repos (1 interview mentions)
* The real name should be shown if possible (not only username)
* External information needed: Linking to other pages of the user (e.g. portfolio website, LinkedIn, blogs, stack overflow, ...) (1 interview mentions)
* External information needed: comparing if the user codes with new technology or just old ones (e.g. Angular, Go, Continuous Integration, Docker) (1 interview mentions)
* Displaying if the user implemented tests (e.g. unit tests) (1 interview mentions)
* External information needed: Timeline of practical experience from university or on the job (e.g. highest completed degree from LinkedIn, Xing, ...) (2 interview mentions)

## Competence
* Overview and transparenz 
* Easy to learn (tooltips)
* works as expected, consitent, feedback, error tolerance
* More visualizations for the right use case that to make data easier to understand (e.g. diagrams, screenshots) (4 interview mentions)
*  Structure needs to be improved. LinkedIn is a lot easier to understand quickly and more intuitive (e.g. profile should look more like a profile) (3 interview mentions)
* Side navigation instead of top navigation with tabs for easier understanding multiple options (1 interview mentions)
* Show organizations as material cards with coding languages (similar as the tooltip that pops up on the current site) (1 interview mentions)
## Security
* Challenge: The [eight interviews](https://github.com/johannesstroebele91/GitHubUser-Dashboard/wiki/Interviews) revealed that data from GitHub appears trustworthy.
* Solution: By pointing out on the dashboard that the data is directly from GitHub, the new solution should also appear trustworthy.
## Social Influence
* comparing job applicants by opening a browser window for each GitHub user and putting them next to each other (3 interview mentions)
* Comparing the user with other users (e.g. based on coding languages, score point system that allows for direct comparison, like on idealo or Amazon)(some say that comparison is not that important and they don't want to use a tool that compares users by e.g. bytes of a certain coding language) (3 interview mentions)
* Display of the social recognition (e.g. amount of collaboration, amount of of followers for the user and the repositories) (4 interview mentions)
***
Resources:
* [Unified theory of acceptance and use of technology](http://www.vvenkatesh.com/wp-content/uploads/2015/11/Venkatesh_Thong_Xu_MISQ_forthcoming.pdf)
* [Measures of effectiveness, efficiency and satisfaction](https://www.researchgate.net/figure/Measures-of-effectiveness-efficiency-and-satisfaction_tbl1_304107978/download)

# 5. Information Architecture
_TODO: needs fixing_
- Tabelle: Logo, Name, Preis, Art, Fälligkeit
- Add-Function
- Backend-Logik: monatl., jährl.
- Overview: kummulierter Preis pro Monat
- Login (Keine Registierung nötig)
- Visualsierungen
    - Kreisdiagramm
    - Balkendiagram
    - Linien-Diagram mit Legende




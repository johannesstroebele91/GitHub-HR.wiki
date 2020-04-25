_This page is concerned with the concept of this project_

**Table of contents**
- [1. Supporting research](#1-supporting-research)
- [2. Scientific relevance](#2-scientific-relevance)
- [3. Project relevance](#3-project-relevance)
- [4. Solution approach](#4-solution-approach)
- [5. Target Group](#5-target-group)
- [6. User Needs](#6-user-needs)
- [7. Information Architecture](#7-information-architecture)

# 1. Supporting research
_In order to create a good design concept, a comprehensive research was necessary_
* [Scientific relevance:](https://github.com/johannesstroebele91/GitHub_User_Dashboard/wiki/Project-Goal): describes why this project is important for science (due to the project being developed for a university course)
* [8 interviews:](https://github.com/johannesstroebele91/GitHub_User_Dashboard/wiki/Interviews) in order to pin point the needs that users really have and exploring the target group, eight interviews were conducted
* [Online research:](https://github.com/johannesstroebele91/GitHub_User_Dashboard/wiki/Online-research) based on the findings of the interviews, a comprehensive online research was conducted to explore the user needs more deeply and avoid build a solution twice

# 2. Scientific relevance
## 2.1. Users are overwhelmed by big data
- Challenge: it is difficult for people to understand the vast amount of the so called _Big Data_
- Solution: help users to understand more fast and easily such complex data by using appropriate data visualizations methods

Resources:
* [What Does Big Data Look Like? Visualization Is Key for Humans](https://www.wired.com/insights/2014/01/big-data-look-like-visualization-key-humans/)
* [Visual Vocabulary](https://github.com/ft-interactive/chart-doctor/blob/master/visual-vocabulary/Visual-vocabulary.pdf)

## 2.2. Users need always the lasted information
- Challenge: it is also problematic, that data changes every second, which can lead to major issues
- Solution: the data needs to be dynamically updated to remain meaningful

Resource: [What Does Big Data Look Like? Visualization Is Key for Humans](https://www.wired.com/insights/2014/01/big-data-look-like-visualization-key-humans/)

# 3. Project relevance
_the scientific user challenges mentioned before are studied based on the following practical case study_ 
* companies often encounter many challenges during technical screening process of the GitHub portfolio from software development job applicants, which was verified by conducting [interviews with business professionals](https://github.com/johannesstroebele91/GitHubUser-Dashboard/wiki/Interviews)
* Examples
   * they struggle to examine the vast amount of data on GitHub user profiles in efficiently and effectively (e.g. bytes of code written in a language in descending order) 
   * it is difficult to compare the profiles side by side (they need to open up profiles in separat windows

# 4. Solution approach
_Create an external web dashboard for companies, which will:_
* display the technical qualifications of GitHub users with appropriate and easy to understand data visualization methods
* leverage all information on the profile that are relevant for the technical screening process
* provide a side by side comparison of GitHub user profiles

# 5. Target Group
The [eight interviews](https://github.com/johannesstroebele91/GitHubUser-Dashboard/wiki/Interviews) revealed the following target groups. The development team was chosen as the main target group, because they profit the most from the dashboard and were the most willing to recommend such a dashboard:_

## 5.1. Development team
* either the whole team, the team lead, or the chief technology officer, the job applicant will work for in the future
* screen only a few job applicants that were preselected by human resources
* need more detailed information
* can verify the technical knowledge of the user via the GitHub profile
* mostly make the final decision with the chief of technology

## 5.2. Human resources
* preselect the job applicants for the development team
* screen many applicant
* need summarized and abstractly visualized user information
* can only in a limited way verify the technical knowledge of the user via the GitHub profile

## 5.3. GitHub users
* are only a sub target group
* are mostly students
* search for other users to work with
* search for companies that hire them
* create their portfolio for:
   * realising their own projects
   * showcase their technical knowledge to companies

# 6. User Needs
_THIS SECTION IS UNDER CONSTRUCTION: The GitHub user dashboard should satisfy mainly the needs of the main target group. These could be the following ones:_
## 6.1. Usefulness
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

# 7. Information Architecture
_THIS SECTION IS UNDER CONSTRUCTION:_
- Tabelle: Logo, Name, Preis, Art, Fälligkeit
- Add-Function
- Backend-Logik: monatl., jährl.
- Overview: kummulierter Preis pro Monat
- Login (Keine Registierung nötig)
- Visualsierungen
    - Kreisdiagramm
    - Balkendiagram
    - Linien-Diagram mit Legende
_This page is concerned with the explaining the goals for this project_

**Table of contents**
- [1. Supporting research](#1-supporting-research)
- [2. Scientific relevance](#2-scientific-relevance)
- [3. Project relevance](#3-project-relevance)
- [4. Solution approach](#4-solution-approach)
- [5. Target Group](#5-target-group)
- [6. Persona](#6-persona)
- [7. User Needs](#7-user-needs)

# 1. Supporting research
_To define a good project goal, a comprehensive research was necessary_
* [Scientific relevance:](https://github.com/johannesstroebele91/GitHub_User_Dashboard/wiki/Project-Goal): describes why this project is important for science (due to the project being developed for a university course)
* [8 interviews:](https://github.com/johannesstroebele91/GitHub_User_Dashboard/wiki/Interviews) to pinpoint the needs that users have and exploring the target group, eight interviews were conducted
* [Online research:](https://github.com/johannesstroebele91/GitHub_User_Dashboard/wiki/Online-research) based on the findings of the interviews, comprehensive online research was conducted to explore the user needs more deeply and avoid build a solution twice

# 2. Scientific relevance
_This project is part of a university lecture. Therefore, it is important that it also has scientific value. This value is explained below_
## 2.1. Users are overwhelmed by big data
- Challenge: it is difficult for people to understand the vast amount of the so-called _Big Data_
- Solution: help users to understand faster and easily such complex data by using appropriate data visualizations methods

Resources:
* [What Does Big Data Look Like? Visualization Is Key for Humans](https://www.wired.com/insights/2014/01/big-data-look-like-visualization-key-humans/)
* [Visual Vocabulary](https://github.com/ft-interactive/chart-doctor/blob/master/visual-vocabulary/Visual-vocabulary.pdf)

## 2.2. Users need always the lasted information
- Challenge: it is also problematic, that data changes every second, which can lead to major issues
- Solution: the data needs to be dynamically updated to remain meaningful

Resource: [What Does Big Data Look Like? Visualization Is Key for Humans](https://www.wired.com/insights/2014/01/big-data-look-like-visualization-key-humans/)

# 3. Project relevance
_The scientific user challenges mentioned before are studied based on the following practical challenges that tech companies often face:_
* verifying the technical qualifications of software development job applicants based on their GitHub portfolio, [validated by the interviews with business professionals](https://github.com/johannesstroebele91/GitHubUser-Dashboard/wiki/Interviews)
   * they struggle to examine the vast amount of data on GitHub user profiles in efficiently and effectively (e.g. bytes of code written in a language in descending order) 
   * it is difficult to compare the profiles side-by-side (they need to open up profiles in separate windows

# 4. Solution approach
_Create an web dashboard for companies that:_
* that enables user to understand the technical qualifications of GitHub users
* use methods like data visualization to make complex data more easy to understand (choose the right method for the right context)
* leverage all information on the profile that is relevant for the technical screening process
* provide a side by side comparison of GitHub user profiles

# 5. Target Group
The [eight interviews](https://github.com/johannesstroebele91/GitHubUser-Dashboard/wiki/Interviews) revealed the following target groups. The development team was chosen as the main target group because they profit the most from the dashboard and were the most willing to recommend such a dashboard:_

## 5.1. Development team
* either the whole team, the team lead, or the chief technology officer, the job applicant will work for in the future
* screen only a few job applicants that were preselected by human resources
* need more detailed information
* can verify the technical knowledge of the user via the GitHub profile
* mostly make the final decision with the chief of technology

## 5.2. Human resources
* preselect the job applicants for the development team
* screen many applicants
* need to be summarized and abstractly visualized user information
* can only in a limited way verify the technical knowledge of the user via the GitHub profile

## 5.3. GitHub users
* are only a sub-target group
* are mostly students
* search for other users to work with
* search for companies that hire them
* create their portfolio for:
   * realizing their own projects
   * showcase their technical knowledge to companies

# 6. Persona
_A persona helps to get a deeper understanding of the target group. This is achieved by creating a fictional, yet realistic, description of a typical target user of the product. The persona for this project is stated as follows:_

**Tim Peterson**
* Age: 42
* Position: software lead
* Status: married
* Location: Stuttgart, Germany
* Hobbies: skiing, games, soccer

**Personality**
* Introvert (less extrovert)
* Thinking (less feeling)
* Judging (less perceiving)

**Technology**
* Social Networking - medium
* Software development - high
* Early adopter - medium

**Needs**
* wants to get the best job applicants for their team (mostly technical qualifications, but also social skills)
* has only little time for screening applicants (buy with developing software applications)
* spends most of the time organizing the technical requirements of software projects and communication with stakeholders

**Background**
* lives in a suburb of Stuttgart with his family
* loves to watch a soccer game during his weekend
* dislikes his long commute to work every day by train
* plays games from time to time to release stress

***
References
* [A Comprehensive Guide To Product Design](https://www.smashingmagazine.com/2018/01/comprehensive-guide-product-design/)
* [Personas Make Users Memorable for Product Team Members](https://www.nngroup.com/articles/persona/)
* [User Persona Template Examples to Make Your Life Easier](https://wpamelia.com/user-persona-template/)

# 7. User Needs
_The GitHub user dashboard should satisfy mainly the needs of the main target group. The development team. The identified needs from the [interviews](https://github.com/johannesstroebele91/GitHub_User_Dashboard/wiki/Interviews) were categorized, to get a better overview. The categorization was done based on a user experience model. It originates from the [Unified theory of acceptance and use of technology](http://www.vvenkatesh.com/wp-content/uploads/2015/11/Venkatesh_Thong_Xu_MISQ_forthcoming.pdf) and [Measures of effectiveness, efficiency, and satisfaction](https://www.researchgate.net/figure/Measures-of-effectiveness-efficiency-and-satisfaction_tbl1_304107978/download) model. The most important categories are usefulness, social influence, competence, and security. The goal of the web dashboard to satisfy most of these needs._

## 7.1. Usefulness
* coding activity: daily, monthly, last year, number of commits (8 interview mentions)
* basic profile information: real name, username, number of repositories, number of followers, pinned repositories, profile picture, website, ... (7 interview mentions)
* more detailed technical information about coding (dig up information from the individual projects) (6 interview mentions)
* easy access all repositories: to be able to go deep into the data (4 interview mentions)
* most stared repositories (1 interview mentions)
* organizations: name, languages used in commits to organization, amount of contributions (1 interview mentions)
* version control usage: branches, number of commits, ... (1 interview mentions)
***
_Optional: not the focus of this project_
* practical experience from university and jobs: e.g. highest completed degree from LinkedIn (2 interview mentions)
* external links: portfolio website, LinkedIn, blogs, stack overflow, ... (1 interview mentions)
* rating for code quality: based on a linter analysis or other methods (1 interview mentions)
* user codes with new technology: e.g. Angular, Go, Continuous Integration, Docker (1 interview mentions)
* tests implemented: e.g. unit tests (1 interview mentions)

## 7.2. Social Influence
* comparison of two or three job applicants: bytes written, coding languages, repositories, stars,  (6 interview mentions)
* display social recognition: e.g. collaborations via organizations or repositories, followers for the user and the repositories) (4 interview mentions)
* comparison via score point system like on [DxOMark](https://www.dxomark.com/) (the opinion of one interviewee was they find a score system for job applicants not socially acceptable (4 interview mentions)

## 7.3. Competence
* data visualizations to make complex data easier to understand: e.g. diagrams, screenshots (4 interview mentions)
* easy to understand navigation: e.g. sidebar instead of top bar with tabs, because of complexity (4 interview mentions)
* tooltips and descriptions to explain difficult technical terms (3 interview mentions)
* improve overall structure: LinkedIn is a lot easier to understand quickly and more intuitive (e.g. profile should look more like a profile) (3 interview mentions)
* organizations as material cards with coding languages: similar to the repositories cards (1 interview mentions)

## 7.4. Security
* GitHub logo and link to the original user profile to convey trust: pointing out that the user data is directly from GitHub (2 interview mentions)
* design similar to GitHub (2 interview mentions)
_This page is about found the right technology for this project. The backend, database, server, and deployment section will be added later (due to the project being part of a relatively small university course). A quick overview of the results can be found in the readme file_

# 1. Frontend frameworks 

| Name    | Popularity | Fun/Learnability | Performance | Out-of-box-dep | Flexibility | Debugging | Popularity (GER) |
|---------|------------|------------------|-------------|----------------|-------------|-----------|----------------------|
| Angular | High       | Low              | Low         | High           | Low         | Easy      | High                 |
| React   | Mid        | Mid              | Mid         | Mid            | Mid         | Difficult | Mid               |
| Vue.js  | Low        | High             | High        | Low            | High        | Medium    | Low            |
***
**Notable**

* Performance & out of the box dependencies & flexibility: Angular comes with many dependencies out of the box, which makes it less flexible than React and Vue.js. This lowers its performance, especially for smaller projects. However, if these mostly very useful dependencies are excluded or used, the performance difference is rather negligible.
* Debugging: Angular uses TypeScript, which reduces the risk of errors significantly, especially in large projects. For smaller ones, the effort of writing type secure mostly outbalances this advantage.
* Fun/Learnability: Angular comes with many dependencies and like React with an older approach. Therefore, Vue.js is more easy and fun to learn.
***
**Reason for choosing Angular**

* Some could argue that it should be coded with Vue.js or React due to the GitHub user dashboard being a small project.
* However, my future job goals, previous knowledge, and the German job market need to be taken into account
   * I want to develop large applications in the future, which favors Angular.
   * The learning disadvantage of Angular is minimized due to my internship at b.telligent and the course "Mobile Web Applications"
   * My job search based on coding languages revealed that companies that build large applications mostly use Angular
      * React is mostly used for mid-sized projects
      * Vue.js is due to its early development phase unrepresented in Germany. 
**References**

* [Angular vs React vs Vue: Which Is the Best Choice for 2020?](https://levelup.gitconnected.com/angular-vs-react-vs-vue-which-is-the-best-choice-for-2020-81f577697c7e)
* [3 Reasons why Angular 6+ is the Future of Enterprise-Scale Web Applications](https://blog.usejournal.com/3-reasons-why-angular-6-is-the-future-of-enterprise-scale-web-applications-7bac6edf133)
* [Angular vs React vs Vue: Which is the Best Choice for 2019?](https://hackernoon.com/angular-vs-react-vs-vue-which-is-the-best-choice-for-2019-16ce0deb3847)
***

# 2. UI component libraries
* [Angular Material](https://material.angular.io/)
* [NGX Bootstrap](https://valor-software.com/ngx-bootstrap/#/)
* [NG Bootstrap (replacing Angular UI Bootstrap)](https://ng-bootstrap.github.io/#/home)
* [Vaadin Components](https://vaadin.com/learn/tutorials/using-web-components-in-angular)
* [Angular Flex Layout](https://github.com/angular/flex-layout)
* [Angular ag-Grid](https://www.ag-grid.com/)
* [NG-Lightning](https://ng-lightning.github.io/)
***
**Resources**

* [11 Angular Component Libraries You Should Know In 2019](https://blog.bitsrc.io/11-angular-component-libraries-you-should-know-in-2018-e9f9c9d544ff)
* [Top Angular Component Libraries to Try in 2020](https://aglowiditsolutions.com/blog/top-angular-component-libraries/)
***
**Reason for choosing Angular Material and Angular Flex Layout**

* Angular Material is widely adopted and was used by the last three companies I worked for
* Angular Flex Layout makes building layouts easy, which Angular Material lacks
* ag-Grid could be used for easily creating responsive tables 
* The other components libraries should be explored more deeply, but this is skipped here due to lack of time

# 3. Version control systems
| Name          | Distributed-VCS                                                                                                                                                                                                                                                                                                                             | Centralized-VCS                                                                                                                   |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| Repository    | Is a distributed model without a central repository but has a complete local repository for every user                                                                                                                                                                                                                                            | Only one central repository which is the server                                                                                   |
| Access        | Allows every user to work completely offline, but the user need a network to share their repositories with other users                                                                                                                                                                                                                          | Every user who needs to access the repository must be connected via a network.                                                      |
| Example tools | Git, Mercurial, Bazaar, BitKeeper, Monotone                                                                                                                                                                                                                                                                                                           | Subversion (SVN), Perforce Revision Control System, CVS                                                                                     |
| Suitability   | **1)** Is suitable for single or more developers because the project repository is distributed to all the developers **2)** can be applied for small or big software projects because it makes less difficult for normal users to contribute to the development **3)** Team located in multiple site or different countries and different timezones | **1)** Only suitable for projects that need only a few users to contribute to the software development **2)** Team located in a single site |

**Comparing Git, Mercurial, Bazaar, BitKeeper, Monotone, SVN**

* Licensing: only BitKeeper has restricted its licensing and therefore is excluded in this comparison
* Outdated: only Monotone, which is why it is excluded in this comparison
* Features: Git has the most features, but therefore is more complicated than Bazaar or Mercurial
* Ease of use: Mercurial and Bazaar are easy compared to Git
* Performance: Git has the best performance, followed by Mercurial and then by Bazaar
* Repository size: Git has the least size, followed by Bazaar and then by Mercurial
* Network protocols: all support HTTP/HTTPS, SSH (Bazaar with plugins SFTP and RSYNC)
* Repository hosting: Git has the most providers (e.g. GitHub), followed by Mercurial and then by Bazaar
* Popularity: Git is most popular, followed by Mercurial and then by Bazaar
***
**Reason for choosing Git**
* today it is most widely adopted VCS
* good for non-linear development due to distributed repository model 
* super-fast and efficient performance
* code changes can be very easily tracked
* has the most features 
* there are many free repository hosting providers
***
**Resources**

* [Version Control System: A Review
](https://www.sciencedirect.com/science/article/pii/S1877050918314819)
* [Version control concepts and best practices
](https://homes.cs.washington.edu/~mernst/advice/version-control.html)
* [Comparison of version-control software
](https://en.wikipedia.org/wiki/Comparison_of_version-control_software)
* [Version Control Systems: Keep Your Code In Order](https://webinerds.com/version-control-systems-keep-your-code-in-order/)
* [Difference between Centralized Version Control and Distributed Version Control](https://www.tutorialspoint.com/difference-between-centralized-version-control-and-distributed-version-control)

# 4. Free Git hosting providers
| Provider  | Free-Plan          | Paid-Plan                                | Data-Plan                           | Tools                                                                                                          |
|-----------|--------------------|------------------------------------------|-------------------------------------|----------------------------------------------------------------------------------------------------------------|
| GitHub    | Free up to 3 users | $4/mo for organizations                  | 10GB free, 5$/mo 50GB+50GB Bandwith | Project management, quality management, wiki                                                                   |
| GitLab    | Unlimited users    | $4/mo tiered pricing                     | 10GB max limit                      | Continuous Integration, project management (paid), wiki (paid), quality management, on-premises (self-hosting) |
| Bitbucket | Free up to 5 users | $4/mo per user                           | 1GB free, $10/mo 100GB              | Continuous Integration, project management, quality management, on-premises (self-hosting)                     |
| Azure     | Free up to 5 users | $3/mo for 10 users, $5.5/mo for 20 users | Unlimited data                      | Continuous Integration, project management                                                                     |

***
**Reason for choosing GitHub**
* GitLab is the best free solution for users that want to get the most bang for the buck
* BitBucket is the best solution for large teams that are prepared to pay for the best 
functionalities
* GitHub was chosen for this project because it has it was used in earlier projects and has only a  slightly worse functionality than GitHub, especially for a single user, as GitHub    
***
**References**

* [Comparison of source-code-hosting facilities
](https://en.wikipedia.org/wiki/Comparison_of_source-code-hosting_facilities)
* [Top GitHub Alternatives to Host Your Open Source Projects](https://itsfoss.com/github-alternatives/)
* [12 Git Hosting Services Compared](https://www.git-tower.com/blog/git-hosting-services-compared/)

# 5. Data sources
 (previously [GitHub REST API v3](https://developer.github.com/v3/))
[GitHub GraphQL API v4](https://developer.github.com/v4/)
# 6. Data visualization tools 
1. [ngx-charts](https://swimlane.github.io/ngx-charts/#/ngx-charts/bar-vertical)
2. [Angular Bootstrap Charts](https://mdbootstrap.com/docs/angular/advanced/charts/)
3. [DlChart](https://chtau.github.io/dlChartDoc/)
4. [ng2-charts](https://valor-software.com/ng2-charts/)
5. [ngx-echarts](https://xieziyu.github.io/ngx-echarts/)
6. [canvasJS](https://canvasjs.com/angular-charts/)
7. [d3.js](https://medium.com/ag-grid/data-visualisation-for-enterprise-with-angular-and-d3-54165a2778a6)
***
**Reason for choosing ngx-charts**
* uses uses d3 for the excellent math functions, scales, axis and shape generators, etc
* uses Angular to render and animate the SVG elements with all of its binding and speed goodness
* allows to customize the styling using CSS
***
References
* [8 Best Angular Chart Libraries](https://www.ngdevelop.tech/best-angular-chart-libraries/)
* [10 best Angular chart libraries](https://www.dunebook.com/angular-chart-library)

# 7. Optional technology
_This section will be added later and will be based probably on the [ME?N Stack](https://en.wikipedia.org/wiki/MEAN_(solution_stack))_
* Database: (e.g. MongoDB)
* Sever framework: (e.g. Express.js)
* Reverse proxy: (e.g. NGINX)
* Operating system: (e.g. Linux)
* Deployment: (e.g. [Netlify](https://netlify.com/))
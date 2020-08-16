## 1.2. Time Distribution
_Overall, making the dash views and the application deployable took quite some time._
![image](https://user-images.githubusercontent.com/33202527/88462425-7243d900-ceab-11ea-8eea-57136d4a1d9c.png)
The other points were also challenging but the time needed was more predictable and therefore easier to manage. One solution could have been to use a ready-to-go Dashboard solution such as Grafana or Kibana. However, due to the larger scope of the projects and the five team members, using this more complex, but flexible solution was the better choice.

# johannes
* Conducing the user research
* Creating design concept (design mockup)
* Researching dashboard solutions and data pipelines (batch vs streaming processing)
* Setting up the basic pages with the routing using Python (was new for me)
* Deploying the Dash application (Flask backend) on the Google Cloud Compute Engine using the Gunicorn Webserver
* Styling the dashboard with Bootstrap and Flexbox
* Project and documentation management
* **Further learnings are written below:**

### 2.5.1 Deploying Dash Application
_This project's Dash application can be deployed on the Google Cloud Compute Engine as follows:_

# MM
The goal was to develop an exam registration page that enables students to easily register and view exams not only on desktop but tablet and mobile devices. The implemented pages of the application are almost completely responsive. The focus was making the mobile and desktop views easy to view and use. For example, all of the pages were made responsive. Further, the text and buttons size were made larger for making it easier to click on mobile devices.

Bootstrap was a great library for coding a responsive application. This was due to the many options for layouting (d-flex), the aesthetically pleasing styling, and the many useful ready-to-use components (e. g. modals, tabs, tables). However, an interactive overview of the possible flex combinations like flexbox.help would have been very helpful (Flexbox Help, 2020).

Making the application accessible via the Internet was more challenging than expected. Especially, setting up the application for being deployable. For example, implementing the static routing, integrating packages using Express, and understanding how HTTP web servers work. Further, the Heroku solution was much easier than the Netilfy solution, which was unexpected. One issue with Heroku is that it needs to load a little after each new access. This is due to the Heroku free version.

The many possibilities of displaying tables on mobile devices were also a great learning (Jarosz, 2019). For tables with fewer columns, rows should be converted to a vertical list for mobile devices to make them easier to read. This is mainly due to horizontal scrolling not being an intuitive interaction pattern for mobile devices. 

For tables with many columns, responsive tables (Bootstrap, 2020d) may be the better solution. One reason for this is that display many lists vertically would require users to scroll for a long time on mobile devices. Also, some of the drawbacks of a responsive table can be negated. Users are most interested in the first columns and the scrollbar can be made always visible (as an attention-getter).

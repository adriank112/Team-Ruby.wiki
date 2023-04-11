# Welcome to the Team Ruby Wiki!

## Project Overview 

The advent of esports into the mainstream has recently emerged within the last few years. The sporting world finally recognizes video game competitions as a professional sport and this acknowledgement gave birth to our organization, Team Ruby. Our website disseminates information, and is an interaction hub for our fans. The main goal is comprised of equally important subgoals achieved by the core pages listed: 

1. The Team Page(s)

Team members are multi-faceted and diverse in both the games they play and the skills they possess. As such, our website has a “Team Page” which contains information on each team member such as game statistics, a list of games they play professionally, and other general information.

2. Event Page(s)

To inform our fans about events being hosted by our organization, as well as events our members intend to participate in, there is an “Events Page”. This page enables fans to view, read, and acquire the information they need to attend, or at least be aware of Team Ruby's timeline of events. 

3. Community Page(s)

In the spirit of transparency, our website includes a “Community Page”, through which team members can post blogs and interact with fans in the comments section.

We achieve our website goals through three types of digital content presented are infographics (on the Team Page), timelines (on the Event Page) and blog posts (on the Community Page).

For our team website, we utilized the following theme:

[Esport X Gaming ](https://wordpress.org/themes/esport-x-gaming/)

This Esport X Gaming theme is a child theme of:

[EcoCoded](https://wordpress.org/themes/ecocoded/)

In this parent theme folder is where most of our customizations went, despite the Parent-Child relationship between the themes, we chose this theme as the "gaming" aesthetic fit the image we had in mind for our website.

***

## Project Team Description 

Team Members: 

* Kheeron<br>
Student ID: 816025975 <br>
Role(s): Developer, Documentation <br>
Lead Editor of the Team Page

* Adrian<br>
Student ID: 816020488<br>
Role(s): Developer, Documentation <br>
Lead Editor of the Event Page

* Nikosi<br>
Student ID: 816027711 <br>
Role(s): Developer<br>
Lead Editor of the Community Page

Collaboration by members on user creation, custom post types, custom fields and deployment.

***

## Website Goals 
This website is built to facilitate our esports team's effort in becoming the best in the world and provide a hub where our fans can keep track of our activities and interact with each other. Team members can also view their stats and progress throughout the season.  
***

## Content Structure 
**Site Map**:<br>

**Team Ruby**

**Team**
- Rocket League
- Valorant
- - Corey Nigra
- - Johann Hernandez
- League of Legends
- - Peng Yiliang
- - Søren Bjerg

**Event**
- -Upcoming Events
- - -Upcoming Tournaments
- - -Upcoming Meet Ups
- -Past Events
- - -Past Tournaments
- - -Past Meet Ups

**Community**
- -Post View
- -Archive
- - -Archive: Category
- - -Archive: Author
<br>

**Content Type**:<br>

Blog Posts<br>
Timelines<br>
Infographics<br>
<br>

**Page Templates**:<br>

Blog Archive Page<br>
Fill Width<br>
Team Page<br>
Events Page<br>
Community Page<br>

***

## Website Design
For our team website, we utilized the following theme:

[Esport X Gaming ](https://wordpress.org/themes/esport-x-gaming/)

This Esport X Gaming theme is a child theme of:

[EcoCoded](https://wordpress.org/themes/ecocoded/)

Popularity:<br>
Esports sites have been rising in attention lately since people view these sites to see game results after placing bets or to simply view the live stream of the tournaments. Purchasing merch to support their favorite team is also a common trend.
Team Ruby's site however does not have any statistics to report since the site is fairly new.<br>

URL Link: https://team-ruby.000webhostapp.com/ 

The reasoning for choosing to build an esports site is that we are quite familiar with the content provided by esports site. As casual gamers we were exposed to big esports teams from games such as League of Legends, Valorant and CSGO. The streaming platform Twitch also made it possible to see these teams compete live in tournaments. Visiting the respective team's website was a way to stay connected and view game results. 
***

## Functionality

Team Page Query<br>
This query checks to see if a custom post type has a thumb nail, if it does get the URL of the thumbnail image and store the results in a variable. The parameter 'large' is also specified in the function to get the URL so that the thumbnail isn't blurry.<br>

Team Page Query 2<br>
This query is in single-team.php which checks to see if a custom post type has data. If there is data then it gets the data and output it under the Recommend Posts heading. The title of the posts is display and the URL to the individual posts are placed in the title.


Community Page Queries<br>
Each post made to the Custom Post Type (Community Blog Post), can be assigned 1 of 2 categories: News Post and Community Post. As a result there are 2 separate types, but similarly structured, queries present on this page and its related pages. These queries are:
* News Query
  * This query retrieves all the posts assigned to the category 'News Post'. This category is primarily used for News Posts which are formal and official statements made by our organization.
* Blog Post Query
  * This query retrieves all the posts assigned to the category 'Category Post'. This category is for our members to casually create posts on interested topics, as well as interact with the community.
<br>
Another, sub-query utilized is for the custom archive page generated when clicking either the Section Title or the user a post was made by in the preview on the community page. This query simply retrieve all the posts as it relates to which link was clicked with no other special filtering in place.

<br>
<br>
Event Page (Template & Query) <br>
<br>
<br>
A custom template was used for the Event page and its related child and grandchildren pages, it can be found at “wp-content/themes/ecocoded/page-templates/page-events.php”, it is features a custom query to get Events and display them in a fashion that is styled to look like a timeline (one of our mentioned digital content types). 
<br>
<br>
The query also gets the custom fields created using Advanced Custom Fields, and displays them in the “timeline item”. That is, the query retrieves the event_type and the event_date in the format 'F j, Y h:i A', which represents the month, day, year, hour, minute and time of day, for example, March 5, 2023 12:00 AM.
<br>
<br>
Finally, the page makes use of variables, a block of switch statements (which are more efficient that if's) and the get_the_ID(); function to determine the current page and set the variables for the event_date and event_type accordingly, for example, for the “Upcoming Tournaments” page, the get_the_ID(); is used to check the id of the page and set the variables accordingly so only dates greater than today and tournament event types are returned on the page. 

<br>
<br>
User Roles:
* Subscriber
* Members
* Team Editors
* Administrator
<br><br>
Files We Edited:<br>

functions.php<br>
page-team.php<br>
page-event.php<br>
community-page.php<br>
new-post.php<br>
blog_post.php<br>
single.php<br>
single-team.php<br>
single-member.php<br>
header.php<br>
page.php<br>
style.css<br>
<br>
All files in mu-plugins folder.
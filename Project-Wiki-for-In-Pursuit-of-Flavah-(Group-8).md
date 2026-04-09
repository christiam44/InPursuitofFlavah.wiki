# Project Overview

In Pursuit of Flavah was designed to serve as a digital hub for the exploration of the local culinary scene. The platform serves to tackle the problem of ‘decision paralysis’ by providing an experience different to the standard food review by turning it into a interactive recommendation engine.
The site manages a detailed library of content categorised by food type and user ratings.
Custom CMS logic will be implemented to allow users to filter through this library of data by utilising an approach similar to a ‘this or that’ game. Users will be provided with a direct path to their ideal recommendations for dining spots based on their real-time preferences which they provided via the feature.

The website also features a more traditional search function which further seeks to minimize the problem of ‘decision paralysis’ by featuring a search function. 

# Project Team Description

Christiam Alexander (816033783) : Lead Developer and System Architect
Responsibilities: Managed the Git repository and developed the custom post types (CPTs) utilized for the website’s function within the mu-plugins environment. Developed the logic for the This-or-That game. Handled the deployment of the live site through the use of InfinityFree.com

Varun Ramchune (816026884):  UI/UX Designer and Project Manager
Responsibilities:  Handled the visual design and theme selection for the website. Outlined the conceptual design for the digital content types, Food Map, the interactive “This-or-That game”. Also assisted in the development of the "Food-Map" recommendation logic and the development of the homepage. Oversaw the completion of the project, kept deadlines and facilitated communication between the team.

Ellis Loubon  (816036770): Quality Assurance
Responsibilities: Performed the quality assurance testing across all website features. Facilitated the rectification of any bugs or errors on the website or in the codebase. Developed and implemented the custom live search plugin "flavah-search" that returns a list different food options registered on the site.

# In Pursuit of Flavah Live Link: 

https://[in-pursuit-of-flavah.gt.tc](https://in-pursuit-of-flavah.gt.tc/)/


#Website Goals

To allow customers to write reviews based on their experiences at the specific vendors when logged in.

To give vendors a platform to advertise their business and new food items as well as gain publicity.



## Intended Audience

The primary audience of the website consists of students at the UWI St.Augustine and local residents of Trinidad and Tobago in large who are looking for an easy way to choose their meals.

## Purpose of the website

-To connect local vendors with a wider digital audience and provide them with the chance to showcase their restaurants and food.

-Facilitating more efficient decision making as it relates to user's meal choices by providing them with an interactive experience.

-To build a space for local food critics and casual enjoyers to share reviews of places they've eaten at and help other users make more informed choices.



# Content Structure

##  Site Map

The website utilizes a hierarchical menu structure for its navigation, ensuring that it is easy to use for new users. The site map is as follows.

Home (Landing Page): A standard homepage with quick access links to different reviews and vendors that exist on the website. Also hosts a button that links to the interactive culinary decision game "This-or-That".

Vendors : An archive of all the local food vendors registered on the site. When clicked, it takes you to the individual blog page of that specific vendor and allows you to leave a review/comment via a form at the bottom of the page. 

Reviews : A archive of all the recently written reviews which can be clicked on to view each one individually.

Food Map : Visual gallery hub that displays the venues of each of the restaurants that are registered on the website.

This or That: An interactive culinary decision making game, designed to help users with the selection of their meal.

<img width="2752" height="1536" alt="image" src="https://github.com/user-attachments/assets/b247a950-373d-4c2a-84b7-205d71ca48ca" />



## Content Types 

## Custom Post Types:        

* Vendors                  

* Food Items               

* Reviews

The chosen digital content category chosen to represent these custom post types (CPTs) was blog posts and reviews.



# Page Templates

The achieve the layout of the website which is seen, the development team utilized the following templates:

front-page.php: Serves as the landing page for the site and features a split-column design implemented to display the latest reviews and vendor spotlights.

single-vendor.php: Displays vendor-specific metadata such as Price Range and Location. Utilizes a relational loop to display the menu items linked to a specific vendor.

archive-vendors: Styled to display a community of local vendors and their food.

single-review.php: Styled to display a single published review as long as the user is logged into the website.


archive-reviews.php: Displays an archived list of reviews published by users in a card-based format.



# Website Design

The theme of the website is Nook by Automattic, found at https://wordpress.com/theme/nook. Despite the popularity of this theme is relatively low which is 30 reviews, it boasts a 4.5 stars rating. The theme, Nook, was chosen due to its classic, elegant and neat page style, which promoted the website to have a food-centric aesthetic with colorful imagery and user-friendly navigation. Additionally, with Nook's two column layout design, integrating the menu items along with the vendors and reviews were easy, as well as, emphasizing visual appeal and accessibility, making it attractive to a broad audience.



# Functionality

Queries were used to provide search functionality to find various menu items across each vendor, as well as, the vendors themselves. Additionally the "This or That" game utilizes queries to display the various menu items for the users to select and then display the final choice and the corresponding vendor.



# User roles and permissions

Customers (Default role) - Allowed to view the vendors and interact with features as well as leave reviews for that vendor via the review form.

Admin- Full permissions. Can add vendors, delete reviews and update them.

Vendors (Vendor Owners) - Can list new food items on the site. Admin assigns this role to the vendor if they have been approved.


# Plugins:

1. Custom Interactive Game (page-game.php) for the template and flavah-game for the plugin functionality.
A custom "This or That" style voting arena for food items.

Features interactive cards and dynamic logic to help users solve decision paralysis.

2. Visual Food Map Grid (page-food-map.php) for the template and flavah-map for the plugin functionality
A dedicated visual grid acting as a "map" of flavors.

Queries and displays all registered Vendor custom post types with high-quality venue images.

Includes custom CSS UI hover-zoom and card-lift interaction effects.

3. Custom Site-Wide Search System or flavah-search

Search overlay triggered by clicking on the magnifying glass icon.

Clean Query Filtering: Programmed via functions.php to bypass default WordPress sample pages.

Optimized Targeting: Configured to return food item post types directly when querying specific foods, streamlining the user journey.

Technical Stack & Architecture
Core: WordPress CMS (PHP)

Custom Post Types: Vendors, Food Items, Reviews

Iconography: Font Awesome 4.7.0 (Enqueued via functions.php)

Version Control: Git & GitHub (Used for maintaining a clean, timestamped development history)


# Installation & Setup
Clone this repository into your local WordPress development environment's theme folder (/wp-content/themes/).

Activate the theme via the WordPress Dashboard under Appearance > Themes.

Ensure that the Advanced Custom Fields (ACF) or custom code for the 'Vendors', 'Food Items', and 'Reviews' post types are active to properly render the queries.

Move flavah-search, flavah-map, flavah-game plugin files to a folder named plugins in wp-content to access functionality.


# # Queries

Showing a maximum of 5 reviews on the archive page at a time.

Match a review to a specific vendor by attaching their name and logo to it.

Display food items that match what is being searched in flava-search.

Food-Map - Select 10 random created posts, and select 2 at a time to put side by side and eliminate one based on selection.


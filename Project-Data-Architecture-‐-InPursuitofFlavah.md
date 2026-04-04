Welcome to the InPursuitofFlavah wiki!


# Custom Post Types (CPTs)

The core of In Pursuit of Flavah is built using 3 distinct custom post types which have been defined in the must-use plugin (mu-plugins/flavah_post_types.php). These 3 CPTS are:

Vendors: Which is used to represent the physical food locations that are featured on the site (e.g., "Mario's Pizzeria")

Food Items: These are the specific menu highlights (e.g., "Pizza")

Reviews: These are the Community-generated feedback and ratings which the website's users can view for help in making purchasing decisions.

# Relationship Mapping

We utilize Advanced Custom Fields (ACF) to create a relational database structure within WordPress:

Food ---> Vendor: Each Food Item is to be linked to a Vendor via the linked_vendor relationship field. This provides the single-vendor.php template with the ability to dynamically pull a specific menu for each restaurant.

Review ---> Vendor: Each review is tied to a vendor, which allows a rating to be calculated for a specific location.

# Custom Template Logic

In order to differentiate In Pursuit of Flavah's custom design from the default blog layout we made the following changes:

single-vendor.php: This php file is responsible for overriding the default post layout to better showcase the vendor's banner, dynamic menu highlights via custom WP_Query, and linked customer reviews.

single-food.php: Specifically created to show individual food items without the default blog sidebar clutter.

#Custom Taxonomies

To help with facilitating our search and filtering function later on, we implemented the custom taxonomies:

Food Type: Which categorizes the type of cuisine customers can select from (e.g., Burgers, BBQ, etc).

Location: Organizes vendors by area.

Live Link for other members to see the site temporarily (only works when my computer is on and site is running)

Live Link: smoggy-arm.localsite.io

username: scarecrow

password: sweltering

Official live link for website hosted using infinityfree.com:

https://[in-pursuit-of-flavah.gt.tc](https://in-pursuit-of-flavah.gt.tc/)/



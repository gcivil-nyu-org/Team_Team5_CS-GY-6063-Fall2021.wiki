Welcome to the Team_Team5_CS-GY-6063-Fall2021 wiki!

# High-Level Context Diagram

<img width="460" alt="Screen Shot 2021-09-28 at 5 46 20 PM" src="https://user-images.githubusercontent.com/33527580/135170341-0cb6a0f7-0825-410c-9467-2c460fa01ea1.png">

# User Personas

There are three types of users: Food Redistributors (organizational-level), Restaurants (organizational-level), and Individuals (single-person).


## Food Redistributor

A food redistributor can create an account and customize their profile with photos and information about their organization (such as a business email, phone number, open hours, and location). This type of user can post on the interactive calendar to advertise events they are hosting (such as a free holiday meal, food giveaways, etc), solicit volunteers, or communicate with the other users on the platform. They can also search for restaurants or other types of food donators by searching in their nearby area, or filtering by food type/cuisine, or filtering by dietary restrictions (this can include but is not limited to: gluten-free, dairy-free, vegetarian, vegan, Kosher, Halal). After selecting restaurants of interest, this user can see what times the restaurant has posted availability for donation. This user can select time slots, which will confirm to the restaurant/food donator that volunteers representing this organization will arrive at the scheduled time slot and pick up the food. This type of user can also flag posts or profiles as inappropriate.


## Restaurant

A restaurant can create an account and customize its profile with photos and information about its organization (such as a business email, phone number, open hours, and location). This type of user can post on the interactive calendar to advertise events they are hosting, or connect with other users on the platform to coordinate food delivery. This type of user will be able to post specific time slots they will have food available for donation, and tag the type of food they have (cuisine, dietary restrictions, etc). When a redistributor selects a time, the restaurant will be able to see that a specific organization will be arriving at that time to pick up the food. This type of user can also flag posts or profiles as inappropriate.


## Individual

An individual can create an account. This type of user can view the interactive calendar and reach out to organizations that are soliciting volunteers. They can also search for redistribution centres or restaurants using the same map/search feature the food redistributors use, and filter by food type/cuisine and dietary restrictions as mentioned before. This type of user can also flag posts or profiles as inappropriate.


## Administrator 

The administrator is a user who has the ability to modify and delete/remove posts from the interactive calendar, or profiles if they have been flagged as inappropriate. The administrator will also be responsible for verifying the identity of the organizations (food redistributor and restaurant) trying to make a profile on the platform to prevent fake profiles. 


# Epics

## Account Registration & Management - Food Redistributor & Restaurant

Food redistributors and restaurants can register on our website by providing a username and password. They can log in using the credentials they created. They can reset their username and password for the account.

* As a food redistributor, I want to create a food redistributor account by providing a business email, username and password.
* As a food redistributor, I want to log into my account using my distribution name and password.
* As a food redistributor, I want to reset my account via email if I forget my password or username.
* As a food redistributor, I want to customize distribution center page, including edit description and upload photos.
* As a food redistributor, I want to update the distribution center profile such as the name, location, business hours, and phone numbers.
* As a food redistributor, I want to submit supporting documentation to verify my authenticity to build trust with restaurants.

By claiming the food redistributor page, the food redistributor will be able to gain access to restaurants information, finalize meeting time, and post events/announcements on the social media platform.

* As a restaurant, I want to sign up a restaurant account by providing a business email, username and password.
* As a restaurant, I want to log into my account using the restaurant name and password.
* As a restaurant, I want to reset my account via email if I forget the password or username.
* As a restaurant, I want to customize restaurant page, including edit description and upload photos.
* As a restaurant, I want to update the restaurant profile such as the restaurant name, location, business hours, and phone numbers.
* As a restaurant, I want to submit supporting documentation to verify my authenticity to build trust with food redistributors.

By claiming the restaurant page, the food restaurant will be able to gain access to food redistributor information, post meeting times, and post available food to be donated.

## Post on Social Platform - Food Redistributor

Food redistributors can post and create events on the interactive calendar to advertise events that they are hosting, convene volunteers and connect with other restaurants or individuals on the platform.

* As a food redistributor, I want to be able to access the interactive calendar to look at the events that are being hosted.
* As a food redistributor, I want to be able to create new events on the calendar and provide information about the event being conducted.
* As a food redistributor, I want to be able to create posts to convene volunteers for an event or for the food redistribution organization itself. 
* As a food redistributor, I want to connect with other restaurants and food donators as a part of organizing an event.

## Finalize Meet Time - Food Redistributor

Food redistributors can respond(confirm a meet time) to posts made by the restaurants about the food availability for pick up.

* As a food redistributor, I want to be notified when a restaurant posts about food availability for donation.
* As a food distributor, I want to be able to select one of the restaurant-specified time slots for food pick-up and confirm it.
* As a food redistributor, I want the restaurant to be notified when I confirm an available time slot.

## Post-Available Meet Time - Restaurant

While creating posts about food availability for donations, restaurants can tag their available time slots for the food to be picked up.

* As a restaurant, I want to post time slots in which food can be picked up by redistributors.
* As a restaurant, I want to be able to get a confirmation receipt, when a food redistributor has selected and confirmed a time slot for food pick-up. 

## Post Available Food - Restaurant

A registered restaurant can create a post specifying that food is available for donation. This post will be pushed as a notification to all the food redistributors who are in reasonable proximity to the restaurant.

* As a restaurant, I want to be able to post about the availability of food for donation to food redistributors.
* As a restaurant, I want to specify information about the type, cuisine, quantity of food and other crucial information while creating a post.
* As a restaurant, I want food redistributors to be notified of my post so that it can be picked up in a timely manner.

## Search for Food - Individual

An individual will be able to search for food availability based on geographical location, food type/cuisine, and dietary restrictions using tags/filters.

* As an individual, I want to use the search feature to find restaurants or food pantries/banks/soup kitchens that are distributing food.
* As an individual, I want to be able to filter the search results by geographical proximity, food type/cuisine, and dietary restrictions.

## Donate Food - Individual

An individual will be able to connect with a food redistribution center and donate excess food.

* As an individual, I want to be able to coordinate with a food redistribution center that is soliciting donations.
* As an individual, I want to be able to donate my excess food to the food redistribution center I have connected and coordinated with.

## Connect with Others - Individual

## Volunteer - Individual

An individual will be able to sign up to volunteer for a food redistribution center (time and place will depend on the needs advertised by the food redistribution center itself).

* As an individual, I want to be able to sign up for a specific time slot to volunteer my time for a food redistribution center that I have found that needs volunteers.

## Authenticate Food Redistributors/Restaurants - Administrator

The administration will be able to authenticate/screen food redistribution centers and restaurants who are interested in signing up for the platform to prevent fake profiles.

* As the admin, I want to be able to ensure real restaurants and real food redistribution centers are the only profiles that are on the platform.
* As the admin, I want to be able to cross-check the name and other business information to ensure the profile is legitimate.

## Moderate Social Platform - Administrator

The administration will be able to remove/delete posts, comments, photos, profiles, or any other content on the interactive calendar if it is flagged as inappropriate.

* As the admin, I want to be able to be notified of posts that have been flagged by the community as inappropriate.
* As the admin, I want to be able to delete any comments, posts, photos, profiles, or any other content that has been flagged.

# Problem Statement
As there are many TV shows coming up each day, it is becoming tougher for a person to pick a show. Our application tries to solve this dilemma of the user by allowing the user to see the most trending shows and what his/her friends are watching.

# Description of the project
There are many TV show content providers such as Netflix, Amazon Video, Hulu, HBO, etc. These content providers are coming up with numerous new shows. This makes it difficult for the user to make a choice as he must spend some time watching few episodes of each show before he decides whether to continue watching it or not. Moreover, he might not come across some good shows. 
Our web application displays the trending TV series. Furthermore, each person is curious about what his/her friends are watching. So, we provide the list of shows being watched by his/her friends.

# High level description of the proposed solution
When a user visits this web application, he can view the trending TV shows. This is achieved by fetching the information from Trakt API.
## List of APIs used
1. Trakt - This provides list currently most watched shows, number of likes and ratings for a TV show.
2. OMDB - This provides images, ratings for a TV show.
3. Facebook's Graph API - This provides the list of friends of a user on Facebook.
A user can login using Facebook or register on the web application. Once he logs in, he can search for a TV show to see the comments and ratings. He can comment on a TV show. He can follow other users, and view other user's profile. He can create a wishlist of shows. 

# Domain Objects
1. TV show
2. Watched shows
3. Followers
4. Following
5. Comments
6. Wishlist


# Human Users
1. Admin
2. Anonymous User
3. Registered User

# Goals of each user
## 1. Admin 
	- Admin can remove any registered user from the website
	- Admin can view all the comments
	- Admin can view the trending TV shows
	- Admin can remove any comments
## 2. Registered User 
	- Registered user can create a wishlist
	- Registered user can follow other registered users
	- Registered user can write a comment
	- Registered user can view currently trending TV shows
	- Registered user can view/edit/update his/her profile
	- Registered user can view other registered user's profiles
	- Registered user can view his/her follower's list
	- Registered user can edit his/her comment
	- Registered user can search a registered user
	- Registered user can search a TV show
## 3. Anonymous 
	- Anonymous user can view trending series
	- Anonymous user can view comments for a series
	- Anonymous user can search a TV show
	- Anonymous user can search a registered user

# User to User Relationship
1. Registered User can follow other Registered Users
2. Registered User can be followed by other Registered Users
3. Registered User can view any registered user
4. Admin can remove a Registered User
5. Admin can view any registered user
6. Anonymous user can view any registered user

# User to Domain Object Relationship
## 1. Registered User
   	- Registered User can view information of a TV show
   	- Registered User can update his/her list of watched shows
   	- Registered User can edit his/her wishlist
	- Registered User can write/edit his/her comments
	- Registered User can view his/her followers list
	- Registered User can view his/her following list
## 2. Admin
	- Admin can view information of a TV show
	- Admin can remove/view all comments
## 3. Anonymous user
	- Anonymous user can view all TV shows
	- Anonymous user can view all comments

# Domain Object to Domain Object Relationship
1. Wishlist has many TV shows
2. TV show has comments
3. Watched shows list has TV shows
	
 
	
	

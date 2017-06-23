# Problem Statement  
As there are many TV shows coming up each day, it is becoming tougher for a person to pick a show. Our application tries to solve this dilemma of the user by allowing the user to see the most trending shows and what his/her friends are watching.  

# Description of the project  
There are many TV show content providers such as Netflix, Amazon Video, Hulu, HBO, etc. These content providers are coming up with numerous new shows. This makes it difficult for the user to make a choice as he must spend some time watching few episodes of each show before he decides whether to continue watching it or not. Moreover, he might not come across some good shows. 
Our web application displays the trending TV series. Furthermore, each person is curious about what his/her friends are watching. So, we provide the list of shows being watched by his/her friends.

# High level description of the proposed solution  
When a user visits this web application, he can view the trending TV shows. This is achieved by fetching the information from Trakt API.  
## List of APIs used  
1. Trakt - This provides list currently most watched shows, number of likes and ratings for a TV show.
2. TMDB - This provides images, ratings for a TV show.  
A user can login using Facebook or register on the web application. Once he logs in, he can search for a TV show to see the comments and ratings. He can comment on a TV show. He can follow other users, and view other user's profile. He can create a wishlist of shows.   

# Domain Objects  
1. TV show  
2. Watched shows  
3. Followers  
4. Following  
5. Comments  
6. Wishlist   
7. Posts  

# Human Users  
1. Admin  
2. Anonymous User   
3. Registered User (Non-actor)   
4. Registered User (Actor)   

# Goals of each user   
## 1. Admin   
        - Admin can create a user   
        - Admin can view all the registered users of the website  
        - Admin can update the information of any registered user  
        - Admin can remove any registered user from the website   
        - Admin can view all the comments  
        - Admin can remove any comment 
        - Admin can update any comment  
        - Admin can view all the posts   
        - Admin can remove any post   
        - Admin can update any post  

## 2. Registered User(Actor/non-actor)
        - Registered user can create a wishlist  
        - Registered user can follow other registered users(actors/non-actors)  
        - Registered user can write a comment on any TV Series  
        - Registered user can view currently trending TV Series  
        - Registered user can view/edit/update his/her profile  
        - Registered user can view other registered user's wishlist and watchedlist    
        - Registered user can view his/her follower's list  
        - Registered user can edit his/her comment  
        - Registered user can search a registered user  
        - Registered user can search a TV Series  
        - Actor can create posts which his/her followers can view  
        - Non-actor can like or dislike the posts of the actors whom he/she is following  
## 3. Anonymous 
        - Anonymous user can view trending TV series  
        - Anonymous user can view comments for a TV series  
        - Anonymous user can search a TV series  

# User to User Relationship  
1. Actor/Non-actor can follow other actor/non-actor  
2. Actor/Non-actor can be followed by other actor/non-actor   
3. Actor/Non-actor can search for any actor/non-actor   
4. Actor/Non-actor can view any actor's/non-actor's Wishlist and Watchedlist  
4. Admin can remove a Registered User  
5. Admin can view any registered user  
6. Admin can update any registered user  
7. Admin can create a registered user  
8. Actor can create posts which the user who follow him or her can view and like/dislike  

# User to Domain Object Relationship  
## 1. Registered User (Actor/Non-actor) 
        - Registered User can view information of a TV series  
        - Registered User can update his/her list of watched series  
        - Registered User can edit his/her wishlist  
        - Registered User can write/edit his/her comments  
        - Registered User can view his/her followers list  
        - Registered User can view his/her following list  
        - Actor can view/edit his/her posts  
        - Non-actor can like/dislike the posts of the actor whom he/she is following  
## 2. Admin  
        - Admin can remove/view/update any comment  
        - Admin can remove/view/update any post  
## 3. Anonymous user  
        - Anonymous user can view all TV series  
        - Anonymous user can view all comments for any TV series  

# Domain Object to Domain Object Relationship
1. Wishlist has many TV series  
2. TV show has many comments  
3. Watchedlist has many TV series  
4. Post can have many likes
	
 
	
	

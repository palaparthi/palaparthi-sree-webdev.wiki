**Link to test:**
[Testing](https://webdev5610-project-trendtv.herokuapp.com/project/index.html#!/)

Users and their roles-
1. bob - non-actor
2. alice - non-actor
3. charly - actor
4. admin - admin

1. Steps to test - A user searching for list of domain objects( TV series):
- Navigate to the home page
- Click on 'Login' on the top right side of the Navbar
- Enter the credentials to login(username- bob password- bob)
- Click on Search icon on the Navbar
- Choose TV Series radio button and enter the title of the TV series
- A list of TV series matching the entered text is shown

2. Steps to test - A user views details of a particular domain object listed in the search results:
- Navigate to the home page
- Click on 'Login' on the top right side of the Navbar
- Enter the credentials to login(username- bob password- bob)
- Click on Search icon on the Navbar
- Choose TV Series radio button and enter the title of the TV series
- A list of TV series matching the entered text is shown
- Click on one particular TV series from the results list
- The details about the selected TV series are displayed

3. Steps to test - A user views all domain objects related to the user:
- Navigate to the home page
- Click on 'Login' on the top right side of the Navbar
- Enter the credentials to login(username- bob password- bob)
- Click on the Profile link on the Navbar
- Click on the Comments link on the Profile page
- A list of comments written by the user are displayed in the Comments page

4. Steps to test - A user views all other users related to the user:
- Navigate to the home page
- Click on 'Login' on the top right side of the Navbar
- Enter the credentials to login(username- bob password- bob)
- Click on the Profile link on the Navbar
- Click on the Followers link on the Profile page
- A list of people following bob is displayed
- Navigate to the Profile link on the Navbar
- Click on the Following link on the Profile page
- A list of people whom bob is following is displayed

5. Steps to test - A user related to a domain object:
- Navigate to the home page
- Click on 'Login' on the top right side of the Navbar
- Enter the credentials to login(username- bob password- bob)
- Click on the Profile link on the Navbar
- Click on Search icon on the Navbar
- Choose TV Series radio button and enter the title of the TV series
- A list of TV series matching the entered text is shown
- Click on one particular TV series from the results list
- The details about the selected TV series are displayed
- On the right side of the screen, there are two icons - heart to add the TV series to bob's Wishlist and toggle icon to add the TV series to bob's Watched list
- On clicking the heart icon, the TV series is added to bob's Wishlist and the icon changes to a star
- On clicking the star icon, a message saying the TV series is already added to bob's Wishlist is displayed
- On clicking the toggle icon, the TV series is added to bob's Watchedlist and the icon changes to a check
- On clicking the check icon, a message saying the TV series is already added to bob's Watchedlist is displayed

6. Steps to test- A domain object related to another domain object
- Navigate to the home page
- Click on 'Login' on the top right side of the Navbar
- Enter the credentials to login(username- bob password- bob)
- Click on the Profile link on the Navbar
- Click on WishList link on the Profile page
- A list of all the TV series present in bob's WishList is displayed
- On clicking a TV series, the details page of that TV series is displayed
- Here, TV series is a domain object and Wishlist is the other domain object. WishList contains a list of TV series.
- Click on the Profile link on the Navbar
- Click on WatchedList link on the Profile page
- A list of all the TV series present in bob's WatchedList is displayed
- On clicking a TV series, the details page of that TV series is displayed
- Here, TV series is a domain object and WatchedList is the other domain object. WatchedList contains a list of TV series.

7. Steps to test- A user related to another user  
- Navigate to the home page  
- Click on 'Login' on the top right side of the Navbar  
- Enter the credentials to login(username- bob password- bob)  
- In the search on the navbar, type 'charly' and choose 'Actor' radio button
- Search results showing up charly are displayed
- Click on follow button for charly
- Logout of bob's profile by clicking on Logout bob on the top right side of the navbar
- Login to charly's account(username- charly password- charly)
- Click on the Profile link on the navbar
- Choose Followers link. Bob's profile appears on the Followers screen.
- Choose Posts link.
- Enter the title and text of the post and click on post button
- Logout of charly's profile by clicking on Logout charly on the top right side of the navbar
- Login to bob's account(username- bob password-bob)
- Click on Profile link on the navbar
- Choose Activity Feed link
- Charly's post is shown here since bob follows charly
- Click on like button of the post
- Logout of bob's profile and login to charly's profile.
- Choose posts.
- On clicking the likes button, bob's name is seen in the list of people who liked the post

8. Steps to test - An admin creates a user
- Navigate to the home page  
- Click on 'Login' on the top right side of the Navbar  
- Enter the credentials to login(username- admin password- admin)  
- On the dashboard, choose users
- Enter the details required in the first row of the table displayed
- Click on '+' sign in the first row
- The new user is added at the last row of the table
- Logout of admin's profile
- Login to the account of the new user created (username- <<name given in the field by admin>> password- <<name given in the field by admin>>)
- Homepage appears with logout <<username>> on the top right side of the navbar

9. Steps to test - An admin lists all users
- Navigate to the home page  
- Click on 'Login' on the top right side of the Navbar  
- Enter the credentials to login(username- admin password- admin)  
- On the dashboard, choose users
- A list of all the registered users is shown

10. Steps to test - An admin edits/updates a particular user
- Navigate to the home page  
- Click on 'Login' on the top right side of the Navbar  
- Enter the credentials to login(username- admin password- admin)  
- On the dashboard, choose users
- A list of all the registered users is shown
- Select the cog icon in the last column of the user to be edited
- The details of the user are copied to the first row
- Edit the required fields.
- Click on tick at the last column of the first row
- The updated information of the user is displayed in the list of the users

11. Steps to test - An admin removes a user
- Navigate to the home page  
- Click on 'Login' on the top right side of the Navbar  
- Enter the credentials to login(username- admin password- admin)  
- On the dashboard, choose users
- A list of all the registered users is shown
- Select the trash icon in the last column of the user to be removed
- The user is removed from the displayed list of the users
- Logout of the admin account
- In the login page, type the username and password of the deleted user
- Error message saying invalid credentials is displayed

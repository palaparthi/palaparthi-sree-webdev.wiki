**Link to test:**
[Prototype](https://webdev5610-project-trendtv.herokuapp.com/project/index.html#!/)


**User-user interactions:**

1. alice can follow bob
2. bob can view alice as his follower
3. alice can search and view bob's profile

**User-domain interactions:**

1. alice can comment on a TV series
2. alice can add a TV series to her wish list/ watched list
3. alice can search any TV series

Testing the prototype:

**User-to-User relation**

1. Log in to bob's profile.
2. Click on the search glyphicon on the navbar and enter "alice" in the search bar and search.
3. List of profiles and TV shows appear in the next page.
4. Look for alice's profile and click on it.
5. In alice's profile page, her wishlist and watchedlist can be seen.
5. In alice's profile page, click on the follow button to start following alice.  

1. Logout from bob's profile. Log in to alice's profile.
2. Navigate to the profile page and click on followers.
3. bob will appear in the followers list.  

1. After logging in to bob's account, navigate to bob's profile page.
2. Click on following list to see the list of people whom bob is following.
4. alice will appear in the following list.
3. Click on unfollow button beside alice's profile in the list to unfollow alice.
4. alice will not appear in the following list in bob's profile and bob will not appear in followers list in alice's profile.  

**User-Domain object relation**

1. Log in to bob's profile and navigate to profile page.
2. Click on comments.
3. A list showing bob's comments appears in the next screen.
4. Click on the TV series of one comment.
5. A page displaying the details of that TV show along with everyone's comments appears.
6. Click on edit button for the comment to be edited to edit and save the edited comment.
7. Once you refresh or go back to the comments page, the edited comment is shown.  
8. To write a new comment, enter the comment in the text area and click on submit.
9. The new comment is seen in the list of comments.  

1. Login to bob's profile.
2. Search for a TV series in the search box.
3. Click on the required TV series from the results displayed.
4. A page with the details of that TV series is shown.
5. Click on the heart symbol to add this series to the wishlist.
6. The series appears in the wishlist section from the profile page.
7. In the wishlist page, click on remove of a series to remove it from the wishlist.
8. This series should not appear in the wishlist section anymore.  

1. Login to bob's profile.
2. Search for a TV series in the search box.
3. Click on the required TV series from the results displayed.
4. A page with the details of that TV series is shown.
5. Click on the list symbol to add this series to the watchedlist.
6. The series appears in the watchedlist section from the profile page.
7. In the watchedlist page, click on remove of a series to remove it from the watchedlist.
8. This series should not appear in the watchedlist section anymore.
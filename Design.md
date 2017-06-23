![](https://www.lucidchart.com/publicSegments/view/40b49662-3124-4dbe-9c75-5117ddba3ead/image.png)
The above data model represents the following entities and relationships:

1. User - User can be one of two types- actor, non-actor. User has details such as- username, password, firstname, 
          lastname, email, profile image.  
2. Domain objects - TV Series, Comments, Watchedlist, Wishlist, Posts are all the domain objects.  
3. User to user relationship -  
      i.   Non-actor can follow a non-actor.  
      ii.  Non-actor can follow an actor.  
      iii. Actor can create posts, which the non-actor who follows the actor and see on the Activity feed and like    
           or dislike the post.  
4. Domain to domain relationship -   
      i.   A Wishlist can have many TV Series.  
      ii.  A Watchedlist can have many TV Series.  
      iii. A TV Series can have many Comments.  
      iv.  A post can have many likes.  
5. One to many relationships -  
      i.   A Wishlist can have many TV Series.  
      ii.  A Watchedlist can have many TV Series.  
      iii. A TV Series can have many Comments.  
      iv.  A post can have many likes.  
6. Many to many relationships -  
      i.   A TV Series can be present in many Wishlists.  
      ii.  An actor/non-actor can be followed by many non-actors/actors.  
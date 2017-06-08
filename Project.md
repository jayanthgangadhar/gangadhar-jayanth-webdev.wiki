### DESCRIPTION:
My project is a movie Web application where users can find information such as the latest movies that are released, movie casts,plot summaries and trailers. The registered users can contribute information to the application by reviewing the movies and the critics can also review the reviews that are posted by fellow users. The registered users of the application also have the option of following or unfollowing other users while the unregistered users can only view the application and do not have the privileges of registered users such as writing reviews or following other users. 

### DOMAIN OBJECTS:
1. User
1. Movie
1. Review

### HUMAN USERS:
1. Movie Fan(Registered User)
1. Critic
1. User(Un-registered User)
1. Admin

### GOALS:
1. Movie Fan: Can check Movies,Cast and crew,movie trailers and post reviews about the movies and can follow other fans.
1. Critic: Can follow other Users,post reviews on movies and other user reviews.
1. Guest User:Can check Movies,Cast and crew,movie trailers and view reviews posted by other users and critics.

### USER RELATIONSHIP TO OTHER USERS:
1.Movie Fan
* Follow/Unfollow other fans
* Follow/Unfollow Critics

2.Critic
* Follow/Unfollow Fans
* Follow/Unfollow other critics
* Review User reviews

3.Admin
* Add/delete user.
* Add/delete critic.

### USER RELATIONSHIP TO DOMAIN OBJECTS:
1.Movie Fan:
* Can view the movie informations such as trailers,ratings and cast.
* Can review movies.

2.Critic:
* Can view and review movies.
* Can review the user reviews.

3.Guest User:
* Can view the movie informations such as trailers,ratings and cast.
* Can check the reviews posted.

### DOMAIN OBJECTS RELATIONSHIP TO OTHER DOMAIN OBJECTS:
User
* User can view the movie information
* User can post reviews

Movie
* Movies are reviewed by registered user
* Also reviewed by critics

Review:
* Can be further reviewed by User(Critic).
* Can be upvoted/downvoted 





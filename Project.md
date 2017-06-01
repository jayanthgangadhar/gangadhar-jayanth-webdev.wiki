### DESCRIPTION:
My project is a football application where the football fans around the world can view the games of different leagues such as the English Premier League , La Liga etc. The users can get fixtures of the different teams, leagues and can get information about the games such as the team news,statistics of the games and view the league standings.The games can then be reviewed by the critics and they can share their views of the games.Users and critics can follow other users.Unregistered User do not have the privileges of following other users or review the games.
 
### DOMAIN OBJECTS:
1. User
1. Football Content
1. Statistics 
1. Schedules

### HUMAN USERS:
1. Guest User
1. Football Fans
1. Critic

### GOALS:
1. Guest User:Check scores,team news,fixtures
1. Football Fans:Check scores,Team news,fixtures,Follow other users,follow favorite teams
1. Critic:Follows Users,post reviews on matches,review teams,players.

### USER RELATIONSHIP TO OTHER USERS:
1.Football Fan
* Follow other fans
* Follow Critics

2.Critic
* Follow Fans
* Follow other critics and review their content.

### USER RELATIONSHIP TO DOMAIN OBJECTS:
1.Football Fan:
* Can view the Match scores
* Can check the fixture lists
* Can Follow different team

2.Guest User:
* Can view the match scores
* Can check the fixtures

3.Critic:
* Can review the matches
* Can review players

### DOMAIN OBJECTS RELATIONSHIP TO OTHER DOMAIN OBJECTS:
User
* User can view the football content
* User can follow football teams

Football content
* Football content consists of team news
* Football content consists of statistics of the games

Statistics:
* Statistics of football teams.
* Statistics of players





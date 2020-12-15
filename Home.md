# Description:

Project “Vasco da Gama” - Explore and meet

The idea of this project is to create an application to allow users to explore the globe and at the same time meet new people.

So how would this work? For simplicity we will display a map. In this map we can show to users points of interest and other interesting facts (I’m still thinking about this part). But here is the most interesting part, users can “check in” in different parts of the map for 24h and if other users find these points/places they can start a chat.


Rules:
* Users are only allowed to check in in one place at a time
* The check in lasts 24h
* While a check in is active, I was thinking to not allow them to explore; Or explore a limited radius and they are supposedly ‘pinned’ to a location


Future ideas:
* Allow users to earn points to unlock more features


Requirements:
* Let’s a build a stateless REST API
* Authentication using JWT
* Database? We can choose from a few, but I would suggest MySQL and we can use Sequelize, it will make our life easier
* Notifications - let’s start with simple email notifications and in-app notifications
* Front end - What frameworks do you want to use? I’m open for suggestions. Depending on how far you want to take the project, we could stick to react and later try react native
* Views
* Landing page
* Login/Registration pages
* Map
* Chat history
* Chat
* Notifications
* Interactions
* Map
* POI click opens modal or page (TBD)
* User pin click - Open modal with additional info and buttons to start chatting
* Click on the map to check-in


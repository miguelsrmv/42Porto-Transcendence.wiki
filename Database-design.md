In this page, a simple overview of the database design of ft_transcendence is presented. Below is the database schema and its ER diagram.

<div class="container">
  <img src="https://github.com/user-attachments/assets/175ad174-f2e7-413f-8d8b-51b1c5c9bdad" alt="Database Schema" width=59% />  
  <img src="https://github.com/user-attachments/assets/45986aeb-cfa4-4d36-a8a3-40eb9d9efd9e" alt="ER Diagram" width=40% />  
</div>



# User Management
- **USER**: Stores user authentication information such as username, email, hashed password, and corresponding salt.   
- **PROFILE**: Stores player details and stats such as wins, losses, experience points, profile picture, full name, and bio.
- **FRIEND**: Handles user friendships, including friendship start date, status, and who sent the request (initiator).   
# Tournament & Matches  
- **TOURNAMENT**: Defines tournaments, including creator, start date, and maximum participants.   
- **TOURNAMENT_PARTICIPANT**: Tracks users participating in a tournament with optional alias and final ranking.   
- **MATCH**: Stores individual match details like date, mode, duration, and associated tournament.   
- **MATCH_SETTINGS**: Defines settings for a match, such as power-ups, ball speed, paddle speed, and map.   
# Gameplay Tracking
- **MATCH_PARTICIPANT**: Links users to matches, recording scored points and whether they won.   
- **MATCH_EVENT**: Logs in-game events (e.g., goal scored, power-up used) with timestamps.   

![ER diagram](https://github.com/user-attachments/assets/7895cc2a-188e-480f-a9d1-a4f5fd44df2c)


### Notes:
- Some views may be created to facilitate fetching certain data (e.g., a leaderboard view that dynamically ranks users based on experience and wins).
- Tournament results will be stored in the Blockchain
- User online status can be handled elsewhere other than the database.


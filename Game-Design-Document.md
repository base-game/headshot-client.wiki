## High-Level Concept/Design

### Game Title
_Your game’s title should communicate the gameplay and the style of the game_

The title of the game is decided to be called **Headshot**. It is a simple and straightforward title that would hint potential players that the game is a form of an arcade shooter, but not reveal too much as the potential player would lose curiosity. The short title also makes it much easier for players to remember.

### Concept Statement
_The game in a tweet: one or two sentences at most that say what the game is and why it’s fun._

A browser-based shooter with an arcade-like aesthetic.

### Genre(s)
_A Single genre is clearer but often less interesting. Genre combinations can be risky. Beware of ‘tired’ genres._

_**Casual | Arcade | Shooter | Top-Down**_

### Target Audience
_Motivations and relevant interests; potentially age, gender, etc.; and the desired ESRB rating for the game._

In hindsight, anyone who can navigate his/her way through a web browser can play the game. But the main target audience would be the _**average college student/working-class citizen**_ who would like to take a quick break from work.

_**The game is meant to be played in short bursts rather than for long time periods.**_

### Unique Selling Points
_Critically important. What makes your game stand out? How is it different from all other games?_

Since the game is planned to be browser-based, the main unique selling point would be accessibility. All the player has to do is to go to a specific URL from any desktop device and jump right into the game without the need of any game-clients or user account. This will be an ideal scenario for the desired target audience.

## Product Design

### Player Experience & Game POV
_Who is the player? What is the setting? What is the fantasy the game grants the player? What emotions do
you want the player to feel? What keeps the player engaged for the duration of their play?_

For this game, the player's or the game's backstory is not important as it is meant to be a casual shooter. All the player needs to know is that he has to get the highest score possible without dying. The game is meant to be a quick competition for the player to compete for the highest score amongst other players that have played the game between a specific time period. After that specific time period is over, the highest scores/scoreboard will reset for a new leaderboard.

The player's point of view will be top-down, as it seems to be the best way for the player to interact in this style of gameplay.

### Visual and Audio Style
_What is the “look and feel” of the game? How does this support the desired player’s experience? What
concept art or reference art can you show to give the feel of the game?_

The game should be fast-paced and family-friendly. Even though the player's point of view via the camera would be top-down, all the game assets would be 3D as it gives the game a more modern look to it. Note that the assets should be very low poly 3D since the game needs to be loaded onto a browser as quickly as possible.

The audio is very important for this game as it is what will make the player feel that he/she is playing in an arcade. The audio-style should be a combination of traditional 8-bit music and modern EDM put together.

The visual style is inspired by the infamous "GTA 2" (shown in the image below) which incorporates a decent 3D aspect to 2D style gameplay. 

![github-large](https://www.appstosoft.com/uploads/files/gta2-003_(1).jpg)

However, the actual gameplay would be similar to the game "Hotline Miami" (show in the image below) where it is not just a fast-paced shooter, but also incorporates the levels in such a way that the player has to come up with a quick strategy to complete each mission. 

![github-large](https://steamcdn-a.akamaihd.net/steam/apps/219150/ss_263387d83df0626c58a484baa8f78f9394074b76.1920x1080.jpg)

All of this but with a less violent and more modern setting. Other inspirations for this game would also be the browser-based battle royale game [surviv.io](https://surviv.io/)

### Game World Fiction
_Briefly describe the game world and any narrative in player-relevant terms (as presented to the player)._

Mainly the player would be fighting robots (NPCs), which would give the player the impression that he/she is fighting against a robot uprising, but it is for the player to decide that as the main game will not provide any backstory.

### Monetization
_How will the game make money? Premium purchase? F2P? How do you justify this within the design?_

The game would be open-source and free-to-play. The current main source of income would be to incorporate ads. Ads will only be shown to a player in one area, and that would be the player's death screen. i.e. The player can choose to revive back into his/her previous game in exchange for watching an advertisement.

However, if the game gains more popularity, the monetization method may change to a donation basis. (i.e. Patreon, Kickstarter, etc).

### Platform(s), Technology, and Scope (brief)
PC or mobile? Table or phone? 2D or 3D? Unity or Javascript? How long to make, and how big a team?
How long to first-playable? How long to complete the game? Major risks?

The core game client will run on a web browser and be developed using the Unity Engine where the 3D assets will be created using Blender 3D. Any back-end API's that are needed for the game client will be developed using Python3 and Flask.

## Detailed & Game Systems Design

### Core Loops
How do game objects and the player’s actions form loops? Why is this engaging? How does this support
the player's goals? What emergent results do you expect/hope to see? If F2P, where are the monetization points?

### Objectives and Progression
How does the player move through the game, literally and figuratively, from tutorial to end? What are their
short-term and long-term goals (explicit or implicit)? How do these support the game concept, style, and
player-fantasy?

### Game Systems
What systems are needed to make this game? Which ones are internal (simulation, etc.) and which does the
player interact with?

### Interactivity
How are different kinds of interactivity used? (Action/Feedback, ST Cog, LT Cog, Emotional, Social, Cultural)
What is the player doing moment-by-moment? How does the player move through the world? How does
physics/combat/etc work? A clear, professional-looking sketch of the primary game UX is helpful.
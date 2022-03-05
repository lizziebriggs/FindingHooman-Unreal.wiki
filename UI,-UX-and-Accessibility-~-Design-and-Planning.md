This page will go through the progression of the UX-, Accessibility- and UI design for the project by [Leenajvp](https://github.com/leenajvp) over the second term of the University Module. The beta prototype have been created in the first term by the original team.

The game was originally created for a game jam where the given theme was "Smell", for the second term this game is completed and extended.


Beta prototype gameplay:


The player's character is a dog (Shiba) that have lost their owner. As they wander around the island styled park they see objects that they can sniff (Interactions on key E) when dialogue pops up from the bottom of the game suggesting if the object belongs to the owner. If it belongs to the owner a "Smell trail" appears and when followed the player will be led to another object or NPC. If the player smells bad-smelling objects such as a bin the screen turns green and has a wavy texture to indicate the bad smell. The game is won by finding the owner when the good smell trails are followed.


Beta prototype:


![map](https://user-images.githubusercontent.com/58009594/151228047-38b402c5-7525-438d-9011-7c2dc311a20a.JPG)

Beta UI:


![MenuCollage](https://user-images.githubusercontent.com/58009594/151229091-ea52bb4c-cafa-409d-965e-38be211d1286.png)


# Planning for the final prototype:


## UX


The game is currently categorised as a puzzle game, however, it is not for now providing the player with a challenge. To maintain the player's interest and possibly reach the flow state, challenging elements need to be introduced to the gameplay. The team will be designing puzzles to implement.



Based on focus group user testing the style of the game was received well, but the camera movements and animations were addressed as confusing. Also, the lack of help for the player of what they are meant to be doing was brought up.



As the game is very playful and interactive, the UI could maintain this approach. See in [sketches](https://github.com/lizziebriggs/FindingHooman-Unreal/wiki/UI,-UX-and-Accessibility-~-Design-and-Planning#ui-sketches) for ideas of implementation.



Based on the user testing, the following items should be considered:
- In-game tutorial at the beginning.
- Designing additional feedback to the player (Sound, Visual, Haptic)
- The camera movements and speed require redesign to avoid usability issues and improve UX, the character should rotate with the camera.
- Animations need to be smoother, increased and redesigned.
- Player guidance features should be improved, such as direction helpers (Should be removable), dialogue requires "next" button advice.
- Implementing an (optional) spatial UI to inform the player of nearby interactive objects.
- Possibly show smell trail also on mini-map.

A new map below is created to support some of the new requirements (detailed gameplay design still in progress):


![Untitled-1](https://user-images.githubusercontent.com/58009594/151231826-ff07b173-530f-4273-a48a-caee879f3fc9.jpg)


## Accessibility:


### Planning the Settings:


- Sound Settings
- Adjustable camera sensitivity
- Reconfigurable controls
- Contrast settings
- Adjustable font size
- Adjustable HUD size
- Optional Spatial UI
- Optional/Dynamic Direction helpers
- Feedback adjustments (for instance, haptic)


### Colour Blindness


As the game does not rely on colour, it should not have a reason to create any unnecessary barriers for those with colour vision deficiencies. Currently, the game uses strong shadows making elements clearly visible, however, the main colour used in the environment is bright green which does not make it very visually pleasing or interesting. As the game elements will be increased (such as collectables and other interactions), higher contrast items will help spot them for all players.


Protanomaly


![Protanomaly](https://user-images.githubusercontent.com/58009594/151227910-5ea0a613-bd70-498e-a5af-d1e79e7f6658.JPG)
Protanopia


![Protanopia](https://user-images.githubusercontent.com/58009594/151227923-f0e2c58b-4733-469e-baee-790e6ac49881.JPG)
Deuteranomaly


![Deuteranomaly](https://user-images.githubusercontent.com/58009594/151227934-e8c7a964-8a18-499f-96a9-c832650b012c.JPG)
Deuteranopia


![Deuteranopia](https://user-images.githubusercontent.com/58009594/151227927-ab685de8-0d42-460f-98dd-145a88dc6dfb.JPG)


The game Calico (Peachy Keen Games, 2020) introduces a nice, calming and pleasing visual style of game that would work as great source of inspiration for the new colour palette.


![image](https://user-images.githubusercontent.com/58009594/151852547-16721b1d-7ef2-4756-a784-bff4114bf909.png)
_Calico, (Peachy Keen Games, 2020)_
![image](https://user-images.githubusercontent.com/58009594/151852669-d2029665-2b29-4fbe-b359-af39da761c68.png)
_Calico, (Peachy Keen Games, 2020)_


My suggestion would be to use smoother green tones and add blue-green/turquoise shades for the natural elements as they are considered calming. Added elements of soft orange and soft pinkish-red would attract the user to maybe explore certain places and create a visually pleasing palette. 


## UI


The UI uses a readable font, however, it could be resizable. The font has a visible contrast to the background but this could be increased slightly, or a darker model could be offered. 
The UI currently uses raster graphics, artists have been asked to change to vector where possible.
The game's UI is currently mainly pink which is easily linked to a more feminine target audience, meaning it may limit the possible audience. Meanwhile maintaining the 'kawaii' style the game style and colour palette could be neutralised to be attractive for all younger players from kids to teens that might not be such fans of pink.


### HUD


- The mini-map needs to be resizable.
- Markers on the map needs to stand out.
- Guiding elements can be increased.


### UI Sketches


Below are some initial sketches that will be developed together with the artists. Also, ideas of making the UI interactive and fun for players are listed.


### Doge Customisation


A metagame will be introduced, allowing the player receive hats by collecting acorns for the squirrel cousins in the park. The UI will implement sound feedback for selections and actions, also subtle feedback on the current selection is given. The 3D model of the dog wearing the hats will be slightly interactable, for instance, if you hover or click on the tail it will wag.


![271983255_1107090946772855_1418819380616343423_n](https://user-images.githubusercontent.com/58009594/151348250-3a0082d7-a89d-4b62-909a-493f7f6f7fd2.jpg)


### Relationships


The relationships tab will show the dogs the player have been interacted with and their relationships. This will help the player to take on more 2side quests2 and become very good friends with the dogs. The dog's profiles could also be interactive; for example, if you tickle the dog's nose they will react.


![272302462_349852486987154_3666255783123744601_n](https://user-images.githubusercontent.com/58009594/151348258-41f70f0e-22b0-451a-a2ab-afd99c444e02.jpg)


### Settings


The specific settings that will be implemented are still under planning as the gameplay and design need to develop further. An idea of a 2D animated dog popping up in some settings could make this menu more fun.


![272537022_325370729516623_4014322765266899416_n](https://user-images.githubusercontent.com/58009594/151348262-b71cc43e-38de-4cc5-91a4-783a3d352b0c.jpg)


Created alpha prototype of the new UI is available [here](https://findinghooman.invisionapp.com/overview/FHUI-ckzy3krxt0l9w014248892ik4/screens). Below is also a video demonstration:



https://user-images.githubusercontent.com/58009594/155888881-fb56c544-47b7-49b7-a0e7-b8d81b442836.mp4




## Actor
Muhammed Göktepe
## Background
Muhammed is a Formula 1 enthusiast. His main interest is on the state-of-art cars that are used in these races and he wants a commmunity that he can post and view cars.
## Scenario
 
* Muhammed first logs in to the application -> Login

* It first looks for a community related to cars, typing "car" to search bar, and enters the community page of the first result.

* In this community, it swipes some posts and could not find the cars that he's interested.

* He also searches for a Formula 1 community but it returns no result.




* So he decides to create his own community on Formula 1: 
  - Name: Formula 1 
  - Image URL: (enter-a-url here)
  - Descrtiption: Community for sharing Formula 1 related content, including race cars, circuits and events.

* After creating the community, he also creates its first post template:
   - Name: Car
   - Description: Post template for posting Formula 1 cars.
   - with fields:
      - Model name: text-field
      - team name: text-field
      - image: image-field
      - production date: date-field
      - comments: text-field

* After that, he creates its first post on his favorite formula 1 car
   - Title: `<Formula1-car-name>`
   - with fields:
      - Model name: `<name-here>`
      - team name: `<team-name-here>`
      - image: `<image-url>`
      - production date: `<date-here>`
      - comments: `<some-trivia>`


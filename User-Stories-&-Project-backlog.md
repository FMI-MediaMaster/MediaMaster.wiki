# User Stories

1. As a user, I want to be able to log in using credentials. (P1)
2. As a user, I want to be able to test the app by using a guest account. (P3)
3. As a user, I want to be able to sign up and log in using some of my already existent accounts, specifically Google and Facebook. (P2)
4. As a user, I want to create my own wishlist. (P1)
5. As a user, I want to filter my items based on different criteria. (P2)
6. As a user, I want to get recommendations based on the media I consumed in the past. (P2)
7. As a user, I want to add notes to the forms of media I've finished. (P2)
8. As a user, I want to have some basic information about a media item when I add it to my library. (P1)
9. As a user, I want to be able to report errors. (P2)
10. As a user, I want to be able to use the application on multiple operating systems(windows, mac, linux). (P3)
11. As a user, I want to see a trailer from YT for the media items that is possible. (P3)
12. As a user, I want to have app achievements. (P3)
13. As a user, I want to see reviews and scores from the critics on every media item. (P2)
14. As a user, I want to create tags and add them to the media items. (P2)
15. As a gamer, I want to have access to the game achievements. (P3)
16. As a gamer, I want to see the platform I played my games on (mobile/pc/console). (P2)
17. As a gamer, I want to find out how much time I've spent playing a game. (P2)
18. As a gamer, I want to have the stats from [How long to beat](https://howlongtobeat.com/) viewable in the app. (P1)
19. As a gamer, I want to automatically import the games from my [Steam](https://store.steampowered.com/) library. (P1)
20. As a reader, I want to automatically import the books from my [Hardcover](https://hardcover.app/) library. (P1)
21. As a manga/anime reader/watcher, I want to automatically import the media from my [MyAnimeList](https://myanimelist.net/) library. (P1)
22. As a movies/tvseries watcher, I want to automatically import the media from my [Trakt](https://trakt.tv/) library. (P1)

Thanks to experience, the user stories were created such that they are: Independent, Negotiable, Valuable to users or customers, Estimable, Small, Testable (INVEST). Priorities are from 1 to 3, where 1 represents high, 2 is medium and 3 is low. When assigning the priorities we kept in mind the idea of creating an MVP first and then adding extra functionalities.

# Planning Poker
![Please contact a contributor of this project!](https://github.com/FMI-MediaMaster/MediaMaster/blob/main/diagrams/planning_poker.png)

# Project Backlog

## EPIC 1 - Authentication

1. Sign up page

    1.1. Sign up

    1.2. Sign out

    1.3. Test functionalities

    1.4. Encrypt user credentials stored in the database

    1.5. Error handling


2. Log in page

    2.1. Log in endpoint

    2.2. Check correctness of credentials

    2.3. Error handling


3. Guest accounts

    3.1. Create guest account functionality with limited access

    3.2. Test guest account functionality and limitations



## EPIC 2 - Library + Wishlist

1. Interfaces

    1.1. Create a navigation menu to switch between media types

    1.2. Create a separate interface for books

    1.3. Create a separate interface for mangas

    1.4. Create a separate interface for movies

    1.5. Create a separate interface for TV series

    1.6. Create a separate interface for animes

    1.7. Create a separate interface for games

2. Endpoints providing all features

    2.1. Create endpoints for accessing the user wishlist

    2.2. Create endpoints for accessing the books collection

    2.3. Create endpoints for accessing the mangas collection

    2.4. Create endpoints for accessing the movies collection

    2.5. Create endpoints for accessing the TV series collection

    2.6. Create endpoints for accessing the animes collection

    2.7. Create endpoints for accessing the games collection


3. Search

    3.1. Implement the search functionality for each interfac

    3.2. Test the search accuracy and performance

3. Filter

    3.1. Filter the games after the time spent playing them

5. Notes

    5.1. Implement the functionality of adding notes for each media

6. Tags

    6.1. Implement the functionality of creating and adding tags for each media



## EPIC 3 - Recommendations

1. Recommend media based on similarities

    1.1. Implement an engine based on user consumption history

    1.2. Integrate the engine with each interface



## EPIC 4 - Games Management

1. Count in-game time

    1.1. Implement a time-tracking feature

    1.2. Display counter for each game

    1.3. Implement the option to change the counted hours

2. Platform on which the game was played

    2.1. Implement the option to choose on which platform the user played the game

    2.2. Implement filtering and sorting based on the platform the game was played on

3. Game achievements



## EPIC 5 - TV Series Management

1. TV Series display

    1.1. Implement episode tracking functionality

    1.2. Design and integrate the functionality into the TV series inteface.



## EPIC 6 - Data Gathering

1. Obtain **metadata** (options + info + recommandations)

    1.1. Obtain data from the [The Internet Game Database](https://www.igdb.com/) REST API  

    1.2. Obtain data from the [HowLongToBeat](https://howlongtobeat.com/) REST API  

    1.3. Obtain data from the [PC Gaming Wiki](https://www.pcgamingwiki.com/wiki/Home) REST API  

    1.1. Obtain data from the [Hardcover](https://hardcover.app/) GraphQL API  

    1.2. Obtain data from the [TMDB](https://www.themoviedb.org/) REST API  

    1.3. Obtain data from the [Anilist](https://anilist.co/) GraphQL API  


2. Obtain **import** data

    2.1. Obtain collection from [Steam](https://store.steampowered.com/)  

    2.2. Obtain collection from [Hardcover](https://hardcover.app/)  

    2.3. Obtain collection from [Trackt](https://trakt.tv/)  

    2.4. Obtain collection from [MyAnimeList](https://myanimelist.net/)  


3. Youtube trailer

    3.1. Implement the option to add a trailer for a media item 

    3.2. Implement a toggling option for the display of the trailer



## EPIC 5 - Product Delivery Process

1. Ensure all backend services of the MediaMaster application are up and properly interconnected

    1.1. Unite all services through Nginx to simplify frontend interactions and routing  

2. Enable each metadata external service to run independently, ensuring modular and isolated operation

3. Enable each import external service to run independently, ensuring modular and isolated operation

4. Provide a Node.js server template from which all other backend services are instantiated

5. Publish each service as a Docker container on Docker Hub and GitHub for easy deployment

6. Provide a TypeScript package template for npm, with packages published on both npm and GitHub

7. Implement automated tests for each service endpoint to ensure functionality and reliability



## EPIC 7 - Miscellanous

1. Error report system
    
    1.1. Implement a system through which users can report errors.

2. Add specific information for each media item

3. Add reviews and scores from critics

4. Add app achievements


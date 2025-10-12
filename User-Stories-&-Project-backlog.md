# User Stories

1. As a user, I want to be able to log in using credentials. (P1)
2. As a user, I want to be able to test the app by using a guest account. (P3)
3. As a user, I want to be able to sign up and log in using some of my already existent accounts, specifically Google and Facebook. (P2)
4. As a user, I want to create my own wishlist. (P1)
5. As a user, I want to filter my items based on different criteria. (P1)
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
20. As a reader, I want to automatically import the books from my [Goodreads](https://www.goodreads.com/) library. (P1)
21. As a manga/anime reader/watcher, I want to automatically import the media from my [MyAnimeList](https://myanimelist.net/) library. (P1)
22. As a movies/tvseries watcher, I want to automatically import the media from my [Trakt](https://trakt.tv/) library. (P1)

Thanks to experience, the user stories were created such that they are: Independent, Negotiable, Valuable to users or customers, Estimable, Small, Testable (INVEST). Priorities are from 1 to 3, where 1 represents high, 2 is medium and 3 is low. When assigning the priorities we kept in mind the idea of creating an MVP first and then adding extra functionalities.

# Planning Poker
![Please contact a contributor of this project!](https://github.com/Andrei137/media-master/blob/main/diagrams/planning_poker.png)

# Project Backlog

## EPIC 1 - Authentication

1. Sign up page

    1.1. Sign up forms

    1.2. Sign up with Google/Facebook

    1.3. Test functionalities

    1.4. Error handling

2. Log in page

    2.1. Log in forms

    2.2. Check correctness of credentials

    2.3. Error handling

3. Guest accounts

    3.1. Create guest account functionality with limited access

    3.2. Test guest account functionality and limitations

## EPIC 2 - Library + Wishlist

1. Interfaces

    1.1. Create a navigation menu to switch between media types

    1.2. Create a separate interface for books

    1.3. Create a separate interface for manga

    1.4. Create a separate interface for movies

    1.5. Create a separate interface for TV series

    1.6. Create a separate interface for anime

2. Search

    2.1. Implement the search functionality for each interfac

    2.2. Test the search accuracy and performance

3. Filter

    3.1. Filter the games after the time spent playing them

4. Notes

    4.1. Implement the functionality of adding notes for each media

5. Tags

    5.1. Implement the functionality of creating and adding tags for each media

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

1. Obtain data

    1.1. Obtain data from [Goodreads](https://www.goodreads.com/) through scraping

    1.2. Obtain data from the [TMDB](https://www.themoviedb.org/) API

    1.3. Obtain data from the [MyAnimeList](https://myanimelist.net/) API

    1.4. Obtain data from the [Trakt](https://trakt.tv/) API

    1.5. Obtain data from the [Metacritic](https://www.metacritic.com/) API

2. Youtube trailer

    2.1. Implement the option to add a trailer for a media item 

    2.2. Implement a toggling option for the display of the trailer

## EPIC 7 - Miscellanous

1. Error report system
    
    1.1. Implement a system through which users can report errors.

2. Add specific information for each media item

3. Add reviews and scores from critics

4. Add app achievements

# Diagrams

## Workflow Diagram

<object data="http://yoursite.com/the.pdf" type="application/pdf" width="700px" height="700px">
    <embed src="https://github.com/Andrei137/media-master/blob/main/diagrams/workflow_diagram.pdf">
        <p>This browser does not support PDFs. Please download the PDF to view it: <a href="https://github.com/Andrei137/media-master/blob/main/diagrams/workflow_diagram.pdf">View PDF</a>.</p>
    </embed>
</object>

## Conceptual Diagram

<object data="http://yoursite.com/the.pdf" type="application/pdf" width="700px" height="700px">
    <embed src="https://github.com/Andrei137/media-master/blob/main/diagrams/conceptual_diagram.pdf">
        <p>This browser does not support PDFs. Please download the PDF to view it: <a href="https://github.com/Andrei137/media-master/blob/main/diagrams/conceptual_diagram.pdf">View PDF</a>.</p>
    </embed>
</object>

## Use Case Diagram

<object data="http://yoursite.com/the.pdf" type="application/pdf" width="700px" height="700px">
    <embed src="https://github.com/Andrei137/media-master/blob/main/diagrams/use_case_diagram.pdf">
        <p>This browser does not support PDFs. Please download the PDF to view it: <a href="https://github.com/Andrei137/media-master/blob/main/diagrams/use_case_diagram.pdf">View PDF</a>.</p>
    </embed>
</object>
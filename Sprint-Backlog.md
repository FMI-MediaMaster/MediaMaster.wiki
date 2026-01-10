## EPIC 1 - Authentication

### 1. Sign up endpoints
1.1. Sign up  
1.2. Sign out  
1.3. Test functionalities  
1.4. Encrypt user credentials stored in the database  
1.5. Error handling  

### 2. Log in
2.1. Log in endpoint  
2.2. Check correctness of credentials  
2.3. Error handling  

### 3. Guest accounts
3.1. Create guest account functionality with limited access   
3.2. Test guest account functionality and limitations  



## EPIC 2 - Library + Wishlist

### 1. Endpoints providing all features
1.1. Create endpoints for accessing the user wishlist  
1.2. Create endpoints for accessing the books collection  
1.3. Create endpoints for accessing the mangas collection  
1.4. Create endpoints for accessing the movies collection  
1.5. Create endpoints for accessing the TV series collection  
1.6. Create endpoints for accessing the animes collection  
1.7. Create endpoints for accessing the games collection  

### 2. Search
2.1. Implement the search functionality for each media type  
2.2. Test the search accuracy and performance  

### 3. Notes
3.1. Implement the functionality of adding notes for each media  



## EPIC 3 - Games Management

### 1. Platform on which the game was played
1.1. Implement the option to choose on which platform the user played the game  



## EPIC 4 - Data Gathering

### 1. Obtain **metadata** (options + info + recommandations)
1.1. Obtain data from the [The Internet Game Database](https://www.igdb.com/) REST API  
1.2. Obtain data from the [HowLongToBeat](https://howlongtobeat.com/) REST API  
1.3. Obtain data from the [PC Gaming Wiki](https://www.pcgamingwiki.com/wiki/Home) REST API  
1.1. Obtain data from the [Hardcover](https://hardcover.app/) GraphQL API  
1.2. Obtain data from the [TMDB](https://www.themoviedb.org/) REST API  
1.3. Obtain data from the [Anilist](https://anilist.co/) GraphQL API  

### 2. Obtain **import** data
2.1. Obtain collection from [Steam](https://store.steampowered.com/)  
2.2. Obtain collection from [Hardcover](https://hardcover.app/)  
2.3. Obtain collection from [Trackt](https://trakt.tv/)  
2.4. Obtain collection from [MyAnimeList](https://myanimelist.net/)  



## EPIC 5 - Product Delivery Process

### 1. Ensure all backend services of the MediaMaster application are up and properly interconnected
1.1. Unite all services through Nginx to simplify frontend interactions and routing  
### 2. Enable each metadata external service to run independently, ensuring modular and isolated operation
### 3. Enable each import external service to run independently, ensuring modular and isolated operation
### 4. Provide a Node.js server template from which all other backend services are instantiated
### 5. Publish each service as a Docker container on Docker Hub and GitHub for easy deployment
### 6. Provide a TypeScript package template for npm, with packages published on both npm and GitHub
### 7. Implement automated tests for each service endpoint to ensure functionality and reliability


## EPIC 6 - Miscellanous

### 1. Add specific information for each media item
### 2. Add scores from critics


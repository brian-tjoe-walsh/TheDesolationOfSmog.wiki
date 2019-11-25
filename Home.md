##Background
For The Record is a data visualization of the popularity and sales of music in the past decade. The music is grouped specifically by artists--represented by large bubbles--and when clicked on the artist's bio/albums/etc will be shown. The artists' bubble size will also be generated based on the amount of record sales/popularity that artist had, over the given period of time. The application will incorporate Spotify's API.

##Functionality & MVP
Given this music sale visualizer, users will be able to:

* Adjust the timeframe for sales/popularity 
* click on artists for more information
* click on links from an artists' "show page" to be directed to similar artists 

The MVP's include: 
* Using D3 in order to create a grid of bubbles
* Artists: they will have information on them, as well as a specific show page

The app also contains an "about" modal describing the background and rules of the game

## Wireframes

![alt text](https://slowcloud-dev.s3-us-west-1.amazonaws.com/ForTheRecord%402x.png "wireframe")
![alt text](https://slowcloud-dev.s3-us-west-1.amazonaws.com/ForTheRecord%402x+(1).png "onClick")

##Architecture and Technologies
This project will be implemented with the following technologies:

* JavaScript with React for the front-end general implementation
* D3: This will be used in order to add modular graphing and data visualization
* Spotify API: This will be used to gain information regarding artist sales

## Implementation Timeline

* Day 1-2:Teach myself D3. From speaking to TA's, this is a reasonable timeframe to learn how to use D3 before beginning the implementation process
* Day 3: Begin working on background grid component with Circles
* Day 4: Incorporate Spotify API with D3 gridding
* Day 5: Work on CSS
* Day 6: Create adjustable metric for data fetching
* Day 7: Finish CSS 

## Bonus Features

* Be able to sort data based on personal music consumption
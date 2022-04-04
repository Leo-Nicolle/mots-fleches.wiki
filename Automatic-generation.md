
# Goal

 Being able to generate a complete, valid grid automatically. It should use a provided dictionary and generate a valid grid. 

# Approach 
 
In [this video](https://www.youtube.com/watch?v=v68zYyaEmEA&ab_channel=3Blue1Brown), the guy explains how he is solving Wordle thanks to information theory. I wonder if I could adapt his approach to my problem. 

**Let's figure it out !**

# Overview of the problem: 

Let's say you have this grid: 


And you want to add the next word. You want to find a word that will let you the most possible next words. 
Something like this: 
![gif-1](https://user-images.githubusercontent.com/7451806/161614111-33f1caeb-8a98-4147-9384-a249b272936a.gif)


Or like This:
![gif-2](https://user-images.githubusercontent.com/7451806/161614141-4c97d262-6fdf-4a65-9cf7-a659650e78d8.gif)


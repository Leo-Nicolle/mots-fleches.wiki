
# Goal

 Being able to generate a complete, valid grid automatically. It should use a provided dictionary and generate a valid grid. 

# Approach 
 
In [this video](https://www.youtube.com/watch?v=v68zYyaEmEA&ab_channel=3Blue1Brown), the guy explains how he is solving Wordle thanks to information theory. I wonder if I could adapt his approach to my problem. 

**Let's figure it out !**

# Overview of the problem: 

Let's say you have this grid: 


And you want to add the next word. You want to find a word that will let you the most possible next words. 
 - How would you compute this ? 
 - Would you change direction each time you add a word ? 
 
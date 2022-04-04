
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


What we want when trying a candidate for the next word, is to know if it is good or not. Let's try to compute a score for a candidate word. *3Blue1Brown*'s idea is to compute the entropy for each word, and pick the word with the highest entropy. If we manage to measure the entropy for our candidates, ie measuring how many words could fit in the grid after this next word is placed, we just need to pick among the lowest entropy words.

### Computing the entropy of a candidate

Let's say we are trying to compute the entropy for the word *next* in this configuration: 
![entropy-1](https://user-images.githubusercontent.com/7451806/161616468-732b1245-f5cc-4359-b4a2-014fbbd5dd8c.png)

For each letter of *NEXT*, there are few things that can happen. We could decide to end the vertical word right after, or make it start right before, or not end it yet:
![entropy-1](https://user-images.githubusercontent.com/7451806/161616339-5833f543-61cb-414c-984a-0de90ddbdfe8.gif)

So, depending on the situation, we are either looking for a word ending by *EN*, or starting *EN*, or containing *EN*. I think we need a data structure storing for each pair of letter and for each index within a word, which words in the dictionnary exist.

![data-struct](https://user-images.githubusercontent.com/7451806/161622640-3d03f030-4282-4841-8925-f6480a9da30c.png)

Or even store the words by length. Like PAIR => INDEX => LENGTH => LIST

So let's say we can get quickly all the words which contains a certain a pair of letter at a certain position, we can compute for each letter of *NEXT* the amount of words which could fit, with the pairs: *EN, VE, IX,OT*. Sum all that up and define pick the highest score. Right ?  

 
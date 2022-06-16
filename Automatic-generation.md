
# Goal

 Being able to generate a complete, valid grid automatically. It should use a provided dictionary and create a dense grid. By dense I mean without any square that is not a definition, nor a letter from a word. Like this:

![Screenshot from 2022-04-04 23-01-20](https://user-images.githubusercontent.com/7451806/161631756-ba354a2e-d696-4674-9bd7-6dce9465cec2.png)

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

So, depending on the situation, we are either looking for a word ending by *EN*, or starting *EN*, or containing *EN*. I think we need a data structure storing for each pair of letter and for each index within a word, which words in the dictionary exist.

![data-struct](https://user-images.githubusercontent.com/7451806/161622640-3d03f030-4282-4841-8925-f6480a9da30c.png)

Or even store the words by length. Like this

![data-struc-2](https://user-images.githubusercontent.com/7451806/161625390-351a5c33-9772-47eb-a52c-33b7968e3aec.png)

Then, while computing the score of a candidate, like the word *NEXT*, I could iterate through all the letters and find how many words could fit in the vertical direction. 

![entropy-2](https://user-images.githubusercontent.com/7451806/161626514-b5033fdc-baa8-4326-b9ca-f06c7d4d9399.gif)

It seems like a good start. It does not seem as good though as *3Blue1Brown*'s distribution. He bakes everything beforehand for each possible, and then can use it fast. If I want to get a similar chart with the entropy of each  possible pattern he could encounter along the game. Which is already huge. Here we need to compute something not exhaustive, less accurate, but still good enough. But what ? 

### Second thought about how to add a new word

Let's say we start with our *PREVIOUS* word. We'll iterate through all the letters and find the best pairing letters. Then we could find the words which maximises the number of best letters: 

 
![search-2](https://user-images.githubusercontent.com/7451806/161635255-31f80236-36ee-444a-b77d-deac7eed2f16.gif)



### Solver

Once we have a way to compute a score for each candidate, what should we use ? Backtracking ? Energy minimising algos ?

what about something like this ? I could iterate through all the letters of my new word, and find the best letters for each position. 
Then I can find among them which words match the best 
![find-words-slow](https://user-images.githubusercontent.com/7451806/162574194-54e3110c-4a3f-4a28-8a71-96ae829d4002.gif)


## Documentation of the current implementation

Everything starts from the `getBestLetter` function, which gives the most probable letter in the dictionary for a position in the grid: 

![getbestletters](https://user-images.githubusercontent.com/7451806/174128553-aadef30a-475d-4395-8250-44168eb4b71b.png)


Now if for each cell we can compute how many words would fit in the best case, then we should fill up the cells with the less candidate words first. And assign them the best letter we could find: 
```javascript
// find the cell we should treat next
const {cell, bestLetters, candidatesPerLetter} = cells.map(cell => {
  const {bestLetters, candidatesPerLetter} = getBestLetter(cell)
  return {bestLetters, candidatesPerLetter, cell}
})
.sort(sortByLessCandidates)

// assign it the best letter
grid[cell.y][cell.x] = bestLetters[0]
```

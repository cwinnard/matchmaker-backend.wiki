## Overview
### The main goal of this project is to match people taking the quiz with adoptable foster dogs in their area based on the results of 6 basic lifestyle questions. 

The quiz criteria and matchmaking algorithm are purposefully very basic. It is not uncommon for foster dogs to be saved by rescues with little to no information about their background. Keeping the quiz criteria to the bare necessities acknowledges that trying to size foster dogs up into a number is an inexact science at best and a fool's errand at worse. Ultimately, the quiz wants to get people to look at foster dogs in their area and fall in love.

Two classes work together to accomplish this goal: the MatchScorrer and the MatchMaker.

## Matchmaking attributes
1) Housing situation of quiz taker
2) Whether the quiz taker has kids, other pets, or both
3) The activity level of the quiz taker
4) The preferred age of the dog
5) The preferred size of the dog
6) The preferred time commitment to be made to the dog

These 6 questions are easy to answer for the quiz taker, lowering the barrier to viewing adoptable foster dogs. They provide a solid baseline that describes a dog that best aligns with their lifestyle.

## The MatchScorrer
When a new foster dog record is fetched from the PetFinder API, the MatchScorrer.getScoreGrid() function is called to set up the information used to match against quiz results. The score grid is an object and each one of the 6 matchmaking attributes is a key on that object. 
```
"scoreGrid": {
      "housing": [
        1,
        1,
        6
      ],
      "kidsPets": [
        0,
        3,
        0,
        3
      ],
      "lifestyleActivity": [
        2,
        4,
        4
      ],
      "age": [
        0,
        6,
        2
      ],
      "size": [
        6,
        2,
        0
      ],
      "timeCommitment": [
        3,
        3, 
        3
      ]
    }
```
Each attribute's value is an array. The indexes of each value line up with the index of the quiz taker's answer to that question. 

## The MatchMaker
For each attribute one value from the array will be selected, then each of those values will be added up to a single match score. 

For Example:
A quiz taker lives in an apartment ("housing" index 2), has no kids or pets ("kidsAndPets" index 3), has a moderately active lifestyle ("lifestyleActivity" index 1), wants a puppy ("age" index 0), wants a small dog ("size" index 0), and wants a moderate time commitment ("timeCommitment" index 1). The front end would post the results to the back end as an array with values [2, 3, 1, 0, 0, 1]. 

To obtain the total match score for a dog, the value at each attribute from the dog's score grid will be added together. 
```
quizResults = [2, 3, 1, 0, 0, 1]
"scoreGrid": {
      "housing": [
        1,
        1,
        **6**
      ],
      "kidsPets": [
        0,
        3,
        0,
        **3**
      ],
      "lifestyleActivity": [
        2,
        **4**,
        4
      ],
      "age": [
        **0**,
        6,
        2
      ],
      "size": [
        **6**,
        2,
        0
      ],
      "timeCommitment": [
        3,
        **3**, 
        3
      ]
    }
6 + 3 + 4 + 0 + 6 + 3 = 22
```

For the quiz taker described, this dog's total match score would be 22. That score would be compared to the match score of other available dogs, then the results will be returned to the front end with the highest match scoring dogs ordered first.
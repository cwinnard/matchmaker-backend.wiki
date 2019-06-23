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
        6,
        6,
        2
      ],
      "kidsPets": [
        0,
        0,
        0,
        0
      ],
      "lifestyleActivity": [
        0,
        2,
        6
      ],
      "age": [
        12,
        0,
        0
      ],
      "size": [
        6,
        2,
        0
      ],
      "timeCommitment": [
        0,
        0,
        6
      ]
    }
```


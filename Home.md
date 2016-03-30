Welcome to the Ire wiki! Here we describe how the little computer program works, or at least how it is supposed to work.
### Introduction

Ire allows you to make a draw for a McMahon Go tournament. It is intended for use with the European Go Rating system, but it is not impossible to use it for another system. Dan or Kyu grades are not used to pair players, ratings are used to pair players. The user interface is absolutely minimalist, we run off command line and text files. The pairing rules we support are based on FIDE's Swiss pairing rules. To help you understand how things work, we have the next section.

###Vocabulary
* rating bar: This is the rating above which all players, excepting those who have to take a bye, are placed in the top group.
* rating floor: The lowest rating to be allowed. If we choose to have a rating floor, then any player with a lower rating has their rating reset to the value of the rating floor.
* top group: The group of players who should be able to win the tournament. All other players would start with a lower McMahon score.
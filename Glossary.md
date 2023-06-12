Here is a list of definitions for words in our project:

# Labyrinth
We want to create a labyrinth app game. The user can traverse the labyrinth and reach the end of the labyrinth.
# Labyrinth Tile
The labyrinth is based on a 5x7 grid. One cell of this grid is a labyrinth tile. You start at the first labyrinth tile and have to unlock the next labyrinth tile to reach the end.
# Puzzle
Within a labyrinth tile, there can be a multiple of puzzles (up to 3) that you have to solve in order to unlock the path to the next labyrinth tile.
## PuzzleArchetype
There are multiple types of implemented puzzles. A labyrinth tile can have multiple puzzles to solve that unlock different paths, but they all share the same puzzle archetype within that labyrinth tile.
### EightTiles
You have to solve the puzzle so that the order of numbers equals 0,1,2,3,4,5,6,7,8
### Memory
You have to find the matching digits to solve the puzzle
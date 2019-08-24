* Each player has a score which will be visible through their position on the scoreboard.

* Each player spawns with score based on the number of players currently in the room.

```javascript
    player.initialScore = 1/sqrt(players.length);
    player.score = player.initialScore;
```

* Spawning a block subtracts from the player score and applies to the block score.
	
```javascript
    block.score = player.score * c;  //c = 0.25
    player.score -= block.score;
```

* When a block is placed, its score is distributed into the cells it occupies.

```javascript
    block.cells.forEach(cell => cell.scores[block.playerId] += block.score / block.cells.length);
```

* When a lines is cleared, score is transferred from its cells to their owners.

```javascript
    lineBonus = Math.pow(clearedLines.length, c);  // c = 2
    clearedLines.foreach(line =>
        line.cells.forEach(cell => 
            cell.scores.forEach((score, playerId) =>
                players[playerId].score += score)));
```

* Player score decreases over time (once per second)
```javascript
    players.forEach(player => player.score *= c);  // c = 0.95
```

* Players will reset if their score is too low. Their score will also be removed from all cells in the grid.
```javascript
    players
        .filter(player => player.score < player.initialScore * c)  // c = 0.25
        .forEach(resetPlayer);
```

* Cells can be in one of two possible states (dead or alive) which is based directly on the sum of the score within the cell.
```javascript
    cell.totalScore = cell.scores.reduce((a, b)=> a + b);
    cell.isAlive = cell.totalScore > c;  // c = 1
```

* Cell score equalises with other neighbours over time (once per second)
```javascript
    cell.scores = [{scores: cell.scores, ratio: c1}, ...cell.neighbours.map(n => {scores: n.scores, ratio: c2}]  // c1 = 1, c2 = 0.25
        .reduce(averageScores);  // merge scores based on ratio c1:c2
```
* Cell score equalises internally over time (once per second)
```javascript
    oldSum = 0, newSum = 0;
    cell.scores.forEach(score => {oldSum += score; newSum += score * Math.exp(score * c)});
    cell.scores = cell.scores.map(score => score * Math.exp(score * c) / newSum * oldSum);
```
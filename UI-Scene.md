> # Level
### Increasing the Level display text by 1: 
`this.events.emit('updateLevel');`<br>
Include at the end of the scene: <br>


***
***

> # Timer
### Start Timer 
`this.events.emit('startTimer');` <br>
add this code where appropriate<br>

### Stop Timer 
`this.events.emit('stopTimer');` <br>
add this code where appropriate<br>

### Access timer
`this.registry.list.TIMER;` <br>
It follows the following format: [ 0, 0, :, 0, 0, 0 ] <br>
index 0+1 --> min / index 2 is just a semicolon , index 2+3 are seconds and the last one, index 5 are the hours played. The semicolon is for easier formatting into strings, but i can change it if it isn't appropriate <br>

### Change Timer from other scene:
`this.registry.set('TIMER', newTimer);`<br>
newTimer follows the following format: [ 0, 0, :, 0, 0, 0 ] <br>
index 0+1 --> min / index 2 is just a semicolon , index 2+3 are seconds and the last one, index 5 are the hours played. <br>


***
***

> # Score
### Access Score
`this.registry.list.SCORE;` <br>
its a number

### Change Score
`this.registry.set('SCORE', newScore);`<br>
newScore is a normal number like 12400. <br>
so you would first access the score change it and set it anew


***
***

> # Lives
### Access Lifes
`this.registry.list.HEARTS;` <br>
its a number

### Change Life
`this.registry.set('HEARTS', newLifeAmount);`<br>
newLifeAmount is a normal number like 5. <br>
so you would first access the score change it and set it anew. <br>
Everytime the Life Amount is changed it will destroy all displayed hearts and display the new amount, so please bound functions to the HEARTS amount in the registry and not the number of heart objects in the object manager
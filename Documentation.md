### Increasing the Level display text by 1: 
`this.events.emit('updateLevel');`<br>
Include at the end of the scene: <br>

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


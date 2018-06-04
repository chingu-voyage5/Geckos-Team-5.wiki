### Increasing the Level display text by 1: 

Include at the end of the scene: <br>
`this.events.emit('updateLevel');`<br>


### Start Timer 
`this.events.emit('startTimer');`
add this code where appropriate<br>



### Stop Timer 
`this.events.emit('stopTimer');`
add this code where appropriate<br>

### Access timer
`this.registry.list.TIMER;`
It follows the following format: [ 0, 0, :, 0, 0, 0 ] index 0+1 --> min / index 2 is just a semicolon , index 2+3 are seconds and the last one, index 5 are the hours played. The semicolon is for easier formatting into strings, but i can change it if it isn't appropriate <br>


### Increasing the Level display text by 1: 

Include at the end of the scene: <br>
`**this.events.emit('updateLevel'); **`<br>


### Start Timer 
add this code where appropriate<br>
**this.events.emit('startTimer');**


### Stop Timer 
add this code where appropriate<br>
**this.events.emit('stopTimer');**


### Access timer
It follows the following format: [ 0, 0, :, 0, 0, 0 ] index 0+1 --> min / index 2 is just a semicolon , index 2+3 are seconds and the last one, index 5 are the hours played. The semicolon is for easier formatting into strings, but i can change it if it isn't appropriate <br>
**this.registry.list.TIMER**

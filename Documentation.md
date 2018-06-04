### Increasing the Level display text by 1: 

Include at the end of the scene: <br>
**this.events.emit('updateLevel'); <br>**


### Start Timer 
add this code where appropriate<br>
**this.events.emit('startTimer');**


### Stop Timer 
add this code where appropriate<br>
**this.events.emit('stopTimer');**


### Access timer
beware that in the level 0 it takes a second until the  
**this.registry.list.TIMER**

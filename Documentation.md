## Increasing the Level display text by 1: 

Include at the end of the scene: <br>
**this.events.emit('updateLevel'); <br>**

## Start Timer 
add this code where appropriate<br>
**this.events.emit('startTimer');**

## receive display timer value : 
you need 2 globale variables: <br> 
**this.timerData;  &     this.scenes; <br>**

Include in your scene at the point you want to collect the timer data: <br>
**this.events.emit('getTimer'); <br>**
<br>
and additionally this piece to receive:<br>
**this.scenes = this.scene.manager.scenes;<br>**
**this.scene.get(this.scenes[this.scenes.length - 1]).events.on('receiveTimer', function (formattedTime, hoursPlayed) { this.timerData = [formattedTime, hoursPlayed]; }, this); <br>**<br>
the data will be stored in this.timerData

## Stop Timer 
add this code where appropriate<br>
**this.events.emit('stopTimer');**

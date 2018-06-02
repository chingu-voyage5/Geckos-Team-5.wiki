## Increasing the Level display text by 1: 

Include at the end of the scene: <br>
**this.events.emit('updateLevel'); <br>**

## receive display timer value : 
you need 2 globale variables: <br> 
**this.timerData;  &     this.scenes; <br>**

Include in your scene at the point you want to collect the timer data: <br>
**this.events.emit('getTimer'); <br>**
<br>
and additionally this piece to receive:<br>
**this.scenes = this.scene.manager.scenes;<br>**
**this.scene.get(this.scenes[this.scenes.length - 1]).events.on('receiveTimer', function (data) { this.timerData = data; }, this); <br>**
**this.levelText = this.add.text(100, 100, this.timerData);**<br><br>

the data will be stored in this.timerData

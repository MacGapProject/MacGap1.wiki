Date         | Change
------------ | -------------
15 May 2014  | macgap.sound methods now optionally take a callback which is called when the sound is finished playing. As well as `macgap.sound.playSystem("Funk");` we can now supply a callback as follows `macgap.sound.playSystem("Funk", function(){console.log('Sound complete')});`

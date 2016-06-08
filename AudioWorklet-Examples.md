# AudioWorklet Examples

### Status

These examples are currently being reworked to reflect WG discussion of 2 June 2016. They may not match the IDL page yet.

### Bitcrusher

Main thread JavaScript code:

```js
window.audioWorklet.import('bitcrusher.js').then(function () {
  let context = new AudioContext();
  let osc = new OscillatorNode(context);
  let amp = new GainNode(context);

  // Create a worklet node. 'BitCrusher' identifies the AudioWorkletProcessor previously
  // registered when bitcrusher.js was imported. The options automatically initialize the
  // correspondingly named AudioParams.

  let bitcrusher = new AudioWorkletNode(context, 'BitCrusher', { 
    bitDepth: 8, 
    frequencyReduction: 0.5
  });

  osc.connect(bitcrusher).connect(amp).connect(context.destination);
  osc.start();
});
```

Audio thread JavaScript code: `bitcrusher.js`

```js
registerAudioWorkletProcessor('BitCrusher', class extends AudioWorkletProcessor {

  static get parameterDescriptors () {
    return [{
      name: 'bitDepth',
      defaultValue: 12,
      minValue: 1
      maxValue: 16 
    }, {
      name: 'frequencyReduction',
      defaultValue: 0.5,
      minValue: 0,
      maxValue: 1
    }]
  }

  constructor (options) {
    // We don't need to look at options: only AudioParams are initialized,
    // which were taken care of by the node.
    super(options);
    this.phase = 0;
    this.lastSampleValue = 0;
  }

  process (inputs, outputs, parameters) {
    let input = inputs[0];
    let output = outputs[0];
    let bitDepth = parameters.bitDepth;
    let frequencyReduction = parameters.frequencyReduction;
    
    for (var channel = 0; channel < output.length; ++channel) { 
      for (var i = 0; i < output[channel].length; ++i) {
        let step = Math.pow(1 / 2, bitDepth[i]);
        this.phase += frequencyReduction[i];
        if (this.phase >= 1.0) {
          this.phase -= 1.0;
          this.lastSampleValue = 
            step * Math.floor(input[channel][i] / step + 0.5);
        }
        output[channel][i] = this.lastSampleValue;
      }
    }
  }

});
```

### VU Meter

#### Global Scope: `vumeternode.js`

```js
class VUMeterNode extends AudioWorkletNode {

  constructor (context, options) {
  
    // Defaulting from AudioNodeOptions
    options.numberOfInputs = 1;
    options.numberOfOutputs = 0;
    options.channelCount = 1;
    
    options.updatingInterval = options.hasOwnProperty('updatingInterval') 
      ? options.updatingInterval 
      : 100;

    super(context, 'VUMeter', options);

    // Mirrored states of AudioWorkletProcessor.
    this.updatingInterval = options.updatingInterval;
    this.volume = 0;
  }

  get updatingInterval() {
    return this.updatingInterval;
  }

  set updatingInterval (intervalValue) {
    this.updatingInterval = intervalValue;
    this.postMessage({ updatingInterval: intervalValue });
  }

  get volume() {
    return this.volume;
  }

  draw () {
    /** Draw the meter based on the volume value. **/
  }

  // handle updated values from audio side
  onmessage (event) {
    if (event.data.hasOwnProperty('volume'))
      this.volume = event.data.volume;
  }
}

var importAudioWorkletNode = window.audioWorklet.import('vumeterprocessor.js');
```

#### AudioWorkletGlobalScope: `vumeterprocessor.js`

```js
var VU_METER_SMOOTHING = 0.9;

registerAudioWorkletProcessor('VUMeter', class extends AudioWorkletProcessor {

  // Note: AudioParam definition can be omitted.

  constructor (options) {
    super(options);
    
    this.volume = 0;
    this.updatingInterval = options.updatingInterval;
    this.nextUpdateFrames = this.interval;
  }
  
  get interval () {
  	return this.updatingInterval / 1000 * this.contextInfo.sampleRate;
  }

  process (inputs, outputs, parameters) {
    // Note that the input will be downmixed to mono.
    var buffer = inputs[0][0];
    var bufferLength = buffer.length;
    var sum = 0, x = 0, rms = 0;

    // Calculated the squared-sum.
    for (var i = 0; i < bufferLength; ++i) {
      x = buffer[i];
      sum += x * x;
    }

    // Caluclate the RMS level and update the volume.
    rms =  Math.sqrt(sum / bufferLength);
    this.volume = Math.max(rms, this.volume * VU_METER_SMOOTHING);

    // Update and sync the volume property with the main thread.
    this.nextUpdateFrame -= bufferLength;
    if (this.nextUpdateFrame < 0) {
      this.nextUpdateFrame += this.interval;
      this.postMessage({ volume: this.volume });
    }
  }
  
  onmessage (event) {
    if (event.data.hasOwnProperty('updatingInterval'))
      this.updatingInterval = event.data.updatingInterval;
  }
});
```

#### Main HTML file

```html
<script src="vumeternode.js"></script>
<script>
  importAudioWorkletNode.then(function () {
    var context = new AudioContext();
    var microphone = GET_MIRCOPHONE(); // e.g) a live input from getUserMedia().
    var vuMeterNode = new VUMeterNode(context, { updatingInterval: 50 });

    microphone.connnect(vuMeterNode);
    requestAnimationFrame(function () {
       vuMeterNode.draw();
    });
  });
</script>
```
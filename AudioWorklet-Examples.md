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

Main thread JavaScript code:

```js
class VUMeterNode extends AudioWorkletNode {
  constructor(context, options) {
    // force options appropriately for this node type (QUESTION: should there be speced defaults?)
    options.numberOfInputs = 1;
    options.numberOfOutputs = 0;
    options.channelCount = 1;
    options.channelCountMode = 'max';

    if (!options.hasOwnProperty('updateInterval') {
      options.updateInterval = 100;   // default the update interval of the meter
    }

    super(context, 'VUMeter', options);

    // initialize mirrored state of the Processor
    this._updateInterval = options.updateInterval
    this._volume = 0;
  }

  // getter/setter pairs to read or mutate audio-side attributes

  get updateInterval() {
    return this._updateInterval;
  }
  set updateInterval(value) {
    this._updateInterval = value;
    postMessage({updateInterval: value});
  }

  // getter function for read-only values provided by audio-side
  get volume() {
    return this._volume;
  }

  // handle updated values from audio side
  onmessage(event) {
    if (event.data.hasOwnProperty('volume')) {
      this._volume = event.data.volume;
    }
  }
}

window.audioWorklet.import('vuMeter.js').then(function () {
  let context = new AudioContext();
  let micNode = ...;  // obtain microphone node from getUserMedia()
  let vuNode = new VUMeterNode(context, { 
    updateInterval: 50,
  });

  micNode.connect(vuNode);

  window.requestAnimationFrame(function(timestamp) {
    if (vuNode) {
      // Draw a bar based on vuNode.volume
    }
  });
});
```

Audio thread JavaScript code: `vuMeter.js`

```js
registerAudioWorkletProcessor('VUMeter', class extends AudioWorkletProcessor {

  const SMOOTHING = 0.9;

  static get parameterDescriptors () {
    return [];  // QUESTION: can this function definition be omitted if there are no AudioParams?
  }

  constructor (options) {
    super(options);  // NOTE: info can become an attribute of type AudioContextInfo that is populated by the superclass constructor

    this.timeToNextUpdate = 0.1 * this.sampleRate;
    this.volume = 0;
    this.updateInterval = 100;  // QUESTION: see note above on duplicated definitions
    this.lastDataValue = 0;
  }

  set updateInterval(value) {
    this.updateFrames = Math.round(value * this.info.sampleRate / 1000);
  }

  process (inputs, outputs, parameters) {
    var buf = inputs[0][0];  // Node forces mono
    var bufLength = buf.length;
    var sum = 0;
    var x;

    // Do a root-mean-square on the samples: sum up the squares...
    for (var i=0; i<bufLength; i++) {
      x = buf[i];
      sum += x * x;
    }

    // ... then take the square root of the sum.
    var rms =  Math.sqrt(sum / bufLength);

    // Now smooth this out with the smoothing factor applied
    // to the previous sample - take the max here because we
    // want "fast attack, slow release."
    this.volume = Math.max(rms, this.volume * SMOOTHING);
    
    // How long has it been since our last update?
    this.timeToNextUpdate -= this.info.framesToProcess / this.info.sampleRate;
    if (this.timeToNextUpdate<0) {
      this.timeToNextUpdate = this.updateFrames;
      postMessage({volume: this.volume});
    }
  }
});
```

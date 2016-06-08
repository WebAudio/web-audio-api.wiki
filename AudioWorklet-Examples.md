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

    if (!options.hasOwnProperty('updateInterval')) {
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
    this.postMessage({ updateInterval: value });
  }

  // getter function for read-only values provided by audio-side
  get volume() {
    return this._volume;
  }

  draw () {
    // draw the meter based on the volume value.
  }

  // handle updated values from audio side
  onmessage(event) {
    if (event.data.hasOwnProperty('volume')) {
      this._volume = event.data.volume;
    }
  }
}

window.audioWorklet.import('vumeternode.js').then(function () {
  let context = new AudioContext();
  let micNode = ...;  // obtain microphone node from getUserMedia()
  let meterNode = new VUMeterNode(context, { 
    updateInterval: 50,
  });

  micNode.connect(meterNode);

  window.requestAnimationFrame(function(timestamp) {
    if (meterNode) {
      meterNode.draw();
    }
  });
});
```

Audio thread JavaScript code: `vumeternode.js`

```js
registerAudioWorkletProcessor('VUMeter', class extends AudioWorkletProcessor {

  // NOTE: const is not available in ES6 yet.
  const SMOOTHING = 0.9;

  constructor (options) {
    super(options);
    this._volume = 0;
    this._lastSampleValue = 0;
    this._nextUpdate = 0.1 * this.contextInfo.sampleRate;
    this._updateInterval = 100;
    this._updateFrames = 100;
  }

  set updateInterval(interval) {
    this._updateFrames = Math.round(interval * this.contextInfo.sampleRate / 1000);
  }

  process (inputs, outputs, parameters) {
    var buffer = inputs[0][0];
    var bufferLength = buffer.length;
    var sum = 0, x = 0, rms = 0;

    // Do a root-mean-square on the samples: sum up the squares...
    for (var i = 0; i < bufferLength; ++i) {
      x = buffer[i];
      sum += x * x;
    }

    // ... then take the square root of the sum.
    rms =  Math.sqrt(sum / bufferLength);

    // Now smooth this out with the smoothing factor applied
    // to the previous sample - take the max here because we
    // want "fast attack, slow release."
    this._volume = Math.max(rms, this._volume * SMOOTHING);
    
    // How long has it been since our last update?
    this._nextUpdate -= bufferLength / this.contextInfo.sampleRate;
    if (this._nextUpdate < 0) {
      this._nextUpdate = this._updateFrames;
      this.postMessage({ volume: this._volume });
    }
  }
});
```

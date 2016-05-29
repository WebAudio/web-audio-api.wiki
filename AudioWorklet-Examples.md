# AudioWorklet Examples

### Bitcrusher

Main thread JavaScript code:

```js
window.audioWorklet.import('bitcrusher.js').then(function () {
  let context = new AudioContext();
  let osc = new OscillatorNode(context);
  let amp = new GainNode(context);
  let bitcrusher = new AudioWorkletNode(context, 'Bitcrusher', { 
    bitDepth: 8, frequencyReduction: 0.5  // QUESTION: how do these become initial AudioParam values?
  });

  osc.connect(bitcrusher).connect(amp).connect(context.destination);
  osc.start();
});
```

Audio thread JavaScript code: `bitcrusher.js`

```js
registerAudioWorkletProcessor('Bitcrusher', class extends AudioWorkletProcessor {

  get parameterDescriptors () {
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

  constructor (info) {
    super();
    this.phase = 0;
    this.lastDataValue = 0;
  }

  process (inputs, outputs, parameters, info) {
    let input = inputs[0];
    let output = outputs[0];
    let bitDepth = parameters.bitDepth;
    let frequencyReduction = parameters.frequencyReduction;
    
    for (var channel = 0; channel < output.length; ++channel) { 
      for (var i = 0; i < info.framesToProcess; ++i) {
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

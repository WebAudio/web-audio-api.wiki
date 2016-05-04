This is a work-in-progress proposal of `AudioWorklet`. The original issues are:
* Importing scripts: https://github.com/WebAudio/web-audio-api/issues/776
* Creating AudioWorkletNode: https://github.com/WebAudio/web-audio-api/issues/777
* Defining AudioWorkletNode: https://github.com/WebAudio/web-audio-api/issues/778
* Messaging: https://github.com/WebAudio/web-audio-api/issues/779


# IDL: AudioWorklet

```webidl
partial interface Window {
    readonly attribute AudioWorklet audioWorklet;
};

interface AudioWorklet {
    Promise<void> import(DOMString url);
};
```

### Examples

```js
window.audioWorklet.import('myGainNode.js').then(function () {
  // Any task depends on myGainNode.js.
});
```

# IDL: AudioWorkletNode

`AudioWorkletNode` reprsents the main thread interface associated with a audio worklet processor that runs on the audio thread. The current proposal supports both patterns: `new` constructor and the factory. 

```webidl
[Constructor(AudioContext audioContext,
    DOMString name, 
    any options, 
    optional AudioNodeDescriptor audioNodeDescriptor)]
interface AudioWorkletNode : AudioNode {
    void postMessage(any message, optional sequence<Transferable> transfer);
    attribute EventHandler onmessage;
}

partial interface BaseAudioContext : EventTarget {
    AudioWorkletNode createAudioWorketNode(DOMString name, 
        any options, 
        optional AudioNodeDescriptor audioNodeDescriptor);
}
```

### Examples

```js
function onAudioWorkletReady() {
  var context = new AudioContext();
  var osc = new OscillatorNode(context);
  var fooNode = new AudioWorkletNode(context, 'fooNode');
  var barNode = new AudioWorkletNode(context, 'barNode');

  osc.connect(fooNode).connect(barNode).connect(context.destination);
}

Promise.all([
  window.audioWorklet.import('fooNode.js'),
  window.audioWorklet.import('barNode.js')
]).then(onAudioWorkletReady);
```

# IDL: AudioNodeDescriptor and AudioParamDescriptor

These dictionaries of descriptor are introduced to address the lack of proper constructors for `AudioParam` and `AudioNode`.

```webidl
dictionary AudioNodeDescriptor {
    unsigned long? numberOfInputs = 1;
    unsigned long? numberOfOutputs = 1;
    unsigned long? channelCount = 1;
    ChannelCountMode? channelCountMode = "max";
    ChannelInterpretation? channelInterpretation = "speakers";
}

dicitonary AudioParamDescriptor {
    DOMString name;
    float? defaultValue = 0;
    float? minValue = -Infinity;
    float? maxValue = Infinity;
}
```

# IDL: AudioWorkletGlobalScope and AudioWorkletProcessor

A JavaScript file imported via `AudioWorklet.import()` will be evaluated in `AudioWorkletGlobalScope`. Also the definition of `AudioWorkletProcessor` class must be done in this scope. User can extend `AudioWorkletProcessor` to define custom audio processing on the dedicated audio thread.

```webidl
interface AudioWorkletGlobalScope : WorkletGlobalScope {
    void registerAudioWorkletProcessor (DOMString name, 
        Function classAudioWorkletProcessor);
};

interface AudioWorkletProcessor {
    readonly attribute float sampleRate;
    readonly attribute sequence<AudioParamDescriptor> parameterDescriptors;
    void process (Float32Array[][] inputs, 
        Float32Array[][] outputs, 
        Object parameters,
        unsigned long bufferLength);
    void postMessage (any message, optional sequence<Transferable> transfer);
    void onmessage ();
}
```

### Examples

```js
// A separate JS file
registerAudioWorkletProcessor('Foo', class extends AudioWorkletProcessor {

  // Per-class AudioParam definition.
  get parameterDescriptors () {
    return [{
      name: 'gain',
      defaultValue: 0.707
    }, {
      /* more descriptors... */
    }];
  }

  // The constructor accepts the initialization data.
  constructor (options) {
    // Calling super() is required for AudioParam initialization.
    super(); 
    this.gain.value = options.gain;
    let someVar = 1 / this.sampleRate;
    /* other initialization tasks */
  }

  // And audio process callback.
  process (inputs, outputs, parameters, bufferLength) {
    // Get |gain| array from gain AudioParam.
    var gainArray = parameters.gain;

    // Multichannel passthrough with gain control.
    for (var output = 0; output < outputs.length; output++) {
      for (var channel = 0; channel < channels.length; channel++) {
        var inputChannel = inputs[output][channel];
        var outputChannel = outputs[output][channel];
        for (var i = 0; i < bufferLength; i++) {
          outputChannel[i] = inputChannel[i] * gainArray[i];
        }
      }
    }
  }
  
  onmessage (event) {
    // Do something with data from main thread.
    var dataForMainThread = { ... };

    // Send data to the main thread.
    this.postMessage(dataForMainThread);
  }
});
```
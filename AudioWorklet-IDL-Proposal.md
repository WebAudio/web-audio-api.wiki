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
    optional any audioNodeOptions)]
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
  var fooNode = new AudioWorkletNode(context, 'fooNode', { gain: 0.707 });
  var barNode = new AudioWorkletNode(context, 'barNode');

  osc.connect(fooNode).connect(barNode).connect(context.destination);
}

Promise.all([
  window.audioWorklet.import('fooNode.js'),
  window.audioWorklet.import('barNode.js')
]).then(onAudioWorkletReady);
```

# IDL: AudioNodeOptions and AudioParamDescriptor

`AudioNodeOptions` is a dictionary for the initialization of new AudioNode constructors. `AudioParamDescriptor` is to define an instance of AudioParam within the class definition of `AudioWorkletProcessor`. These dictionaries are introduced to address the lack of proper constructors for `AudioParam` and `AudioNode`.

```webidl
dictionary AudioNodeOptions {
    unsigned long numberOfInputs;
    unsigned long numberOfOutputs;
    unsigned long channelCount;
    ChannelCountMode channelCountMode;
    ChannelInterpretation channelInterpretation;
}

dicitonary AudioParamDescriptor {
    DOMString name;
    float defaultValue = 0;
    float minValue = -Infinity;
    float maxValue = Infinity;
}
```

Also the `AudioNodeOptions` dictionary can be extended to define node-specific properties.

```webidl
dictionary BiquadFilterNodeOptions : AudioNodeOptions {
    DOMString type;
    float frequency;
    float Q;    
    float gain;
}
```

# IDL: AudioWorkletGlobalScope and AudioWorkletProcessor

A JavaScript file imported via `AudioWorklet.import()` will be evaluated in `AudioWorkletGlobalScope`. Also the definition of `AudioWorkletProcessor` class must be done in this scope. User can extend `AudioWorkletProcessor` to define custom audio processing on the dedicated audio thread.

```webidl
interface AudioWorkletGlobalScope : WorkletGlobalScope {
    void registerAudioWorkletProcessor (DOMString name, 
        Function classAudioWorkletProcessor);
};

dictionary AudioContextInfo {
    float playbackTime;
    unsigned long sampleRate;
    unsigned long framesToProcess;
};

[Constructor(AudioContextInfo info)]
interface AudioWorkletProcessor {
    readonly attribute sequence<AudioParamDescriptor> parameterDescriptors;
    void process (Float32Array[][] inputs, 
        Float32Array[][] outputs, 
        Object parameters, 
        AudioContextInfo info);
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
  constructor (info) {
    // Calling super() is required for AudioParam initialization.
    super(); 
    this.lastUpdated = info.playbackTime;
  }

  // And audio process callback.
  process (inputs, outputs, parameters, info) {
    // Use |AudioContextInfo| to query the time stamp or sample rate.
    this.lastUpdated = info.playbackTime;

    // Get |gain| array from gain AudioParam.
    var gainArray = parameters.gain;

    // Multichannel passthrough with gain control.
    for (var output = 0; output < outputs.length; output++) {
      for (var channel = 0; channel < channels.length; channel++) {
        var inputChannel = inputs[output][channel];
        var outputChannel = outputs[output][channel];
        for (var i = 0; i < info.framesToProcess; i++)
          outputChannel[i] = inputChannel[i] * gainArray[i];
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
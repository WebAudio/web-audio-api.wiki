**NOTE: This content is not up-to-date. See [the current Editor's Draft](https://webaudio.github.io/web-audio-api/#AudioWorklet) for your reference.**

---

This is a work-in-progress proposal of `AudioWorklet`. The original issues are:
* Importing scripts: https://github.com/WebAudio/web-audio-api/issues/776
* Creating AudioWorkletNode: https://github.com/WebAudio/web-audio-api/issues/777
* Defining AudioWorkletNode: https://github.com/WebAudio/web-audio-api/issues/778
* Messaging: https://github.com/WebAudio/web-audio-api/issues/779


# Interfaces in Main Thread

### AudioWorklet

```webidl
partial interface Window {
    readonly attribute AudioWorklet audioWorklet;
};

interface AudioWorklet {
    Promise<void> import(DOMString moduleUrl);
};
```

### AudioNodeOptions

The dictionary `AudioNodeOptions` is for the initialization of new AudioWorkletNode constructors. It is also passed via structured cloning to help initialize the custom subclass of `AudioWorkletProcessor` registered for this node's `type` String.

Entries in this dictionary whose names that correspond to `AudioParam`s defined by the custom AudioWorkletProcessor are used to automatically initialize the values of these parameters upon node creation.

```webidl
dictionary AudioNodeOptions {
    unsigned long numberOfInputs;
    unsigned long numberOfOutputs;
    unsigned long channelCount;
    ChannelCountMode channelCountMode;
    ChannelInterpretation channelInterpretation;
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


### AudioWorkletNode

`AudioWorkletNode` represents the main thread interface associated with an audio worklet processor that runs on the audio thread. The current proposal supports both patterns: `new` constructor and the factory. 

```webidl
[Constructor(AudioContext audioContext,
    DOMString name, 
    optional AudioNodeOptions options)]
interface AudioWorkletNode : AudioNode {
    void postMessage(any message, optional sequence<Transferable> transfer);
    attribute EventHandler onmessage;
}

partial interface BaseAudioContext : EventTarget {
    AudioWorkletNode createAudioWorketNode(DOMString name, 
        optional AudioNodeOptions options);
}
```

## Examples

```js

// Define the main thread behavior on AudioWorkletNode.
class FooNode extends AudioWorkletNode {
  constructor (context, options) {
    super(context, 'foo', options);
    if (options.hasOwnProperty('gain')
      this.gain.value = options.gain;
  }
}

function onAudioWorkletReady() {
  var context = new AudioContext();
  var osc = new OscillatorNode(context);
  var fooNode = new FooNode(context, { gain: 0.707 });
  var barNode = new AudioWorkletNode(context, 'barNode');

  osc.connect(fooNode).connect(barNode).connect(context.destination);
}

Promise.all([
  window.audioWorklet.import('fooNode.js'),
  window.audioWorklet.import('barNode.js')
]).then(onAudioWorkletReady);
```

* If AudioWorkletNode lacks the definition of the corresponding processor, it should throw.

# Interfaces in Audio Thread

### AudioParamDescriptor

`AudioParamDescriptor` is to define an instance of AudioParam within the class definition of `AudioWorkletProcessor`. It is introduced to address the lack of proper constructors for `AudioParam`.

```webidl
dicitonary AudioParamDescriptor {
    DOMString name;
    float defaultValue = 0;
    float minValue = -Infinity;
    float maxValue = Infinity;
}
```

### AudioContextInfo

This is to get context-related information inside of `AudioWorkletProcessor`.

```webidl
dictionary AudioContextInfo {
    float playbackTime;
    unsigned long sampleRate;
};
```

### AudioWorkletProcessor

```webidl
[Constructor(AudioContextInfo info)]
interface AudioWorkletProcessor {
    static readonly attribute sequence<AudioParamDescriptor> parameterDescriptors;
    readonly attribute AudioContextInfo contextInfo;
    void process (Float32Array[][] inputs, 
        Float32Array[][] outputs, 
        Object parameters);
    void postMessage (any message, optional sequence<Transferable> transfer);
    void onmessage ();
}
```

### AudioWorkletGlobalScope

A JavaScript file imported via `AudioWorklet.import()` will be evaluated in `AudioWorkletGlobalScope`. Also the definition of `AudioWorkletProcessor` class must be done in this scope. User can extend `AudioWorkletProcessor` to define custom audio processing on the dedicated audio thread.

```webidl
interface AudioWorkletGlobalScope : WorkletGlobalScope {
    void registerAudioWorkletProcessor (DOMString name, 
        Function audioWorkletProcessorDefinition);
};
```

## Examples

```js
// A separate JS file
registerAudioWorkletProcessor('Foo', class extends AudioWorkletProcessor {

  // Per-class AudioParam definition.
  static get parameterDescriptors () {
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
    super(options);
    this.lastUpdated = this.contextInfo.playbackTime;
    this.oneOverFs = 1 / this.contextInfo.sampleRate;
  }

  // And audio process callback.
  process (inputs, outputs, parameters) {
    // Use |AudioContextInfo| to query the time stamp or sample rate.
    this.lastUpdated = this.contextInfo.playbackTime;

    // Get |gain| array from gain AudioParam.
    var gainArray = parameters.gain;

    // Multichannel passthrough with gain control.
    for (var output = 0; output < outputs.length; output++) {
      for (var channel = 0; channel < channels.length; channel++) {
        var inputChannel = inputs[output][channel];
        var outputChannel = outputs[output][channel];
        for (var i = 0; i < outputChannel.length; i++)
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

# Construction order

1. Start AudioWorkletNode constructor().
2. Start super() in AudioWorkletNode: `this` as in AudioWorkletNode is accessible after this point.
3. Start super() in AudioWorkletProcessor: AudioParams are created at this point.
4. Run the rest of AudioWorkletProcessor constructor().
5. Return to AudioWorkletNode constructor() and finish the rest: the parameter initialization happens here.
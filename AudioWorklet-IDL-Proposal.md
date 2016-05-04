This is a work-in-progress proposal of `AudioWorklet`. The original issues are:
* Importing scripts: https://github.com/WebAudio/web-audio-api/issues/776
* Creating AudioWorkletNode: https://github.com/WebAudio/web-audio-api/issues/777
* Defining AudioWorkletNode: https://github.com/WebAudio/web-audio-api/issues/778
* Messaging: https://github.com/WebAudio/web-audio-api/issues/779


## IDL: AudioWorklet

```webidl
partial interface Window {
    readonly attribute AudioWorklet audioWorklet;
};

interface AudioWorklet {
    Promise<void> import(DOMString url);
};
```

## IDL: AudioWorkletNode

`AudioWorkletNode` reprsents the main thread interface associated with a audio worklet processor that runs on the audio thread. The current proposal supports both patterns: `new` constructor and the factory. 

```webidl
[Constructor(DOMString name, 
    AudioContext audioContext, 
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

## IDL: AudioNodeDescriptor and AudioParamDescriptor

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

## IDL: AudioWorkletGlobalScope and AudioWorkletProcessor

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
    attribute EventHandler onmessage;
}
```
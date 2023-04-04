DSP are programs in the hundreds vs hundres of thousands of lines. Thus assembly is often used because speed is the differentiation factor. 'For every dollar made with a DSP in C, two dollars are made with a DSP in assembly' [source](https://www.dspguide.com/ch28/5.htm). The best of all worlds is write the program in C but use Assembly for critical calculations. 

- [Glicol](https://glicol.org/) - algol music editor in rust/wasm, audio worklet-web audio. 

### Web Assembly and Web Audio API 


[Web Audio Api Specification](https://webaudio.github.io/web-audio-api/#introductory)
* Modular routing paradigm
* AudioNode objects with inputs and outputs
* Source node has no inputs and one output
* Destination ode has one input and no outputs 
* All routiung happens within an AudioContext containing a single AudioDestinationNode

Simple example:
```javascript
const context = new AudioContext();

function playSound(){
const source = context.createBufferSource();
source.buffer = someBuffer;
source.connect(context.destination);
source.start(0);
}

```

complex example
```javascript
// 3 sources
// reverb
// compressor

let context;

let compressor;
let reverb;
let lowpassFilter;
let waveShaper;
let panner;

let source01;
let source02;
let source03;

let dry01;
let dry02;
let dry03;

let wet01;
let wet02;
let wet03;

let mainDry;
let mainWet;

function RoutingGraph(){
	context = new AudioContext();

	//create effects nodes 
	lowpassFilter = context.createBiquadFilter();
	waveShaper = context.createWaveShaper();
	panner = context.createPanner();
	compressor = context.createDynamicsCompressor();
	reverb = context.createConvolver();

	//main wet/dry
	mainDry = context.createGain();
	mainWet = context.createGain();

	//compressor is final node route before destination
	compressor.connect(context.destination);
	//connect wet and dry outs to compressor
	//current graph looks like this: -> wet,dry -> compressor -> destination
	mainDry.connect(compressor);
	mainWet.connect(compressor);
	
	//reverb to main wet
	//current graph looks like this:
	//  reverb -> mainWet -> compressor -> destination
	// 	--------> mainDry -> compresspr -> destination 
	reverb.connect(mainWet);

	//create 3 sources 
	source01 = context.createBufferSource();
	source02 = context.creatBufferSource();
	source03 = context.createOscillator();

	source01.buffer = carEngineBuffer;
	source02.buffer = planeEngineBuffer;
	source03 = context.createOscillator();

	//connect source 01
	//current graph looks like this
	//  ----------------------------> dry01------------> mainDry    
	//  source01 -> lowpassFilter----------------------------- -> compressor -> destination 
	//  ----------------------------> wet01 -> reverb -> mainWet 

	dry01 = context.createGain();
	wet01 = context.createGain();
	source01.connect(lowpassFilter);
	lowpassFilter.connect(dry01);
	lowpassFilter.connect(wet01);
	dry01.connect(mainDry);
	wet01.connect(reverb);

	//connect source02 
	//current graph same as above but replace lowpassFilter with waveShaper
	//
	dry02 = context.createGain();
	wet02 = context.createGain();
	source02.connect(waveShaper);
	waveShaper.connect(dry02);
	waveShaper.connect(wet02);
	dry02.connect(mainDry);
	wet02.connect(reverb);

	//source03 graph
	// ---------------> dry03 ------------> mainDry 
	// source03 -> panner -----------------------> compressor -> destination 
	// ---------------> wet03 ->  reverb -> mainWet
	dry03 = context.createGain();
	wet03 = context.createGain();
	source03.connect(panner);
	panner.connect(dry03);
	panner.connect(wet03);
	dry03.connect(mainDry);
	wet03.connect(reverb);

	// start sources
	source01.start(0);
	source02.start(0);
	source03.start(0);


}

```

```javascript
const audioContext = new AudioContext();
const buffer = audioContext.createBuffer(1, audioContext.sampleRate *1, audioContext.sampleRate )
const channelData = buffer.getChannelData(0)
const audioSource = audioContext.createBufferSource()
audioSource = buffer
const gain = audioContext.createGain()
gain.gain.setValueAtTime(0.05, 0)
gain.connect(audioContext.destination)

```

##### References

[Industrial Audio Classification](https://github.com/SingingData/Industrial-Audio-Classification)

[Vroom Data](https://github.com/SingingData/Vroom)


(2019) An audio-worklet based Signal Engine for a Live Coding Environment

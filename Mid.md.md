# Guitar Tuner with Machine Learning Pitch Detection Model  
Refer to _Ukulele Tuner with Machine Learning_  
Learning ml5.js, p5.js,  
changing the guitar tune,  
beautifying original design interface.
## ml5.js  
### Why ml5.js
>ml5.js aims to make machine learning approachable for a broad audience of artists, creative coders, and students.  
The library provides access to machine learning algorithms and models in the browser, building on top of TensorFlow.js with no other external dependencies.

When using **ml5**....  
its going to load the model files from a URL,  
you might actually put the URL into your code.  
**ml5** might just know the URL _Automatically_,  
its saved on a Google server or some other server,  
its saved on GitHub and pointed to by **ml5**.

## Sound: PitchDetection
### Description
A pitch detection algorithm is a way of estimating the pitch or fundamental frequency of an audio signal.  
This method allows to use a pre-trained machine learning pitch detection model to estimate the pitch of sound file.

At present ml5.js only supports the CREPE model.  
This model is a direct port of [github.com/marl/crepe](https://github.com/marl/crepe) and only works with direct input from the browser microphone.

### Quickstart
```js
const audioContext = new AudioContext();
// const MicStream = MicStream
const pitch = ml5.pitchDetection(
  './model/',
  audioContext,
  MicStream,
  modelLoaded,
);

// When the model is loaded
function modelLoaded() {
  console.log('Model Loaded!');
}

pitch.getPitch((err, frequency) => {
  console.log(frequency);
});
```
Ask for a pitch, then when it hears something, it console logs it.

### Usage
#### Initialize
```js
const detector = ml5.pitchDetection(model, audioContext, stream, callback);

```
#### Parameters
* **model:** REQUIRED. The path to the trained model. Only [CREPE](https://github.com/marl/crepe) is available for now. Case insensitive.  
* **audioContext:** REQUIRED. The browser audioContext to use.  
* **stream MediaStream:** REQUIRED. The media stream to use.  
* **callback:** Optional. A callback to be called once the model has loaded. If no callback is provided, it will return a promise that will be resolved once the model has loaded.  


## p5.js  
getAudioContext()  
is actually a helper function in p5.js

# [Guitar Tuner Remake](https://editor.p5js.org/cynthia1231/sketches/asAaz0Kg0)


## REFERANCE
[YouTube I](https://www.youtube.com/watch?v=1b9-O7pnUcg&t=5911s)  
[YouTube II](https://www.youtube.com/watch?v=F1OkDTUkKFo&list=PLRqwX-V7Uu6YPSwT06y_AEYTqIwbeam3y&index=21)  
[ml5.js](https://ml5js.org/)  
[CREPE: A Convolutional REpresentation for Pitch Estimation](https://github.com/marl/crepe)  
[Hannah Davis](http://www.hannahishere.com/)  
[How to turn any GitHub repo into a CDN](https://gomakethings.com/how-to-turn-any-github-repo-into-a-cdn/)  
[Online Tone Generator](https://www.szynalski.com/tone-generator/)  
[Note Frequency](https://pages.mtu.edu/~suits/notefreqs.html)

# WebAudio
The AudioComponents integrate the WebAudio-API into FUDGE. WebAudio allows for a wide range of audio application and manipulation including sound generation, effects and spatial location and emission. It is a system using so called Audio-Graphs and is completely separated from the DOM and WebGL. To learn more about the api, see https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API  

# Implementation
Using the Audioclasses of FUDGE, it is possible to connect the Audio-Graphs to FUDGE-Graphs to create auditive experiences matching the visual impressions.

## AudioManager
Extends the standard AudioContext for integration with FUDGE-graphs and creates a default object at startup to be addressed as `AudioManager.default`. It contains a master gain, and accepts a node as the root of the graph to listen to and a ComponentAudioListener to describe the reception of the audio.

## 
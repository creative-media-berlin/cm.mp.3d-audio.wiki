# Sound

## OpenAL

OpenAL (Open Audio Library) is a cross-platform audio application programming interface (API) written in C. Similar to OpenGL it is designed for creating 3D environmental effects. Its API enables multichannel rendering three-dimensional positional audio [:paperclip: source](https://en.wikipedia.org/wiki/OpenAL).

`Source objects`, `audio buffers` and a `listener` objects are used to define all data sources and positions in a tree dimensional space. Theoretically, it also supports multi sinks. 

## Web Audio API

Web Audio API is an audio API which enables creating, manipulating and controlling of sound via Javascript. It is included in Javascript. So no import is necessary. The Web Audio API is a WebKit-only technology which means that it will always need a browser to work. There are some project that started to rebuild that library for server side (head less) application (using nodeJS for example) but they cover only a little part of the full available power of Web Audio API client or browser side.

This API also allows 3d audio positioning using the `AudioListener` object and choosing one of many different types of `panningModel` e.g. [__"HRTF"__ (Head related transform function)](http://blog.codinghorror.com/3d-positional-audio-and-hrtfs/)


* [Getting started](http://creativejs.com/resources/web-audio-api-getting-started/) (external link)
* [Tutorial 1](http://mmckegg.github.io/web-audio-school/) (external link)
      * [Subtractive Synthesis](web-audio-api-tutorial-1) (external link)
* [Synthesizing sound](sound/web-audio-api/sound-synthesis)
* [Samples](http://webaudioapi.com/samples/) (external link)
* [3D Sound with Web Audio API](sound/Web-Audio-API/3d-Sound-with-Web-Audio-API) 

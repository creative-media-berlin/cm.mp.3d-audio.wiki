The web audio api provides a few methods to calculate 3D audio. Most of the calculation process is done by the "panner" object. A panner declares a relationship between the listener and the given sound source where the panner is created from. 

There are three different distance models which declare how the volume of a sound is calculated through the distance between the listener and the sound source:

- linear
- exponential
- inverse

The linear distance model is the only one which can have a volume (or also called gain) value of zero. The other two will always calculate a gain value greater than zero. The linear distance model sounds not very much realistic because the volume of a sound source goes down by the formular 1 : distance value and not linear. That is the reason why we build our own gain calculation models, which are four in total. 
 
## Custom Distance Models

The y-axis is representing the gain (g) and the x-axis represents the distance (d) of the listener to the sound source. All calculations have the properties to start with the value 1 and decrease to the given plate center on the x-axis, which will be declared by the maximum distance (m) value of the sound source.

### Continous
Formula: 
![continous_formula](/uploads/a3947479f01fefa789aaf744ee3edf9b/continous_formula.png)

![continoues](/uploads/0b2dd9d75b1b95750ed73b34e3b80268/continoues.png)


### Slow
Formula:
![slow_formula2](/uploads/fdfd3ec0ff75d89f9f5a0b8994a566fe/slow_formula2.png)

![slow](/uploads/617b5b564fadd33f38a601ac9b20936d/slow.png)

### Fast
Formula:
![fast_formula](/uploads/78d6885c627fd372c30cf00fc4771cf4/fast_formula.png)

![fast](/uploads/a32e056c41f1db0b796b7b1f0977c3f5/fast.png)

### Steep
Formula:
![steep_formula](/uploads/177e62f01455d6e5d9bdfc91c2fdeca4/steep_formula.png)

![steep](/uploads/e9d2f36a44006a8869f4d79a4757ed34/steep.png)




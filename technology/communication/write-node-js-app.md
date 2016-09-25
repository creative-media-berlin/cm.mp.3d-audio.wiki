# Server & Bluetooth Headset communication

* install npm module: [bluetooth-serial-port](https://www.npmjs.com/package/bluetooth-serial-port) (included in package.json)
* `$ apt-get install build-essential libbluetooth-dev`

* usage:

```javascript
var btSerial = new (require('bluetooth-serial-port')).BluetoothSerialPort();
 
btSerial.on('found', function(address, name) {
    btSerial.findSerialPortChannel(address, function(channel) {
        btSerial.connect(address, channel, function() {
            console.log('connected');
 
            btSerial.write(new Buffer('my data', 'utf-8'), function(err, bytesWritten) {
                if (err) console.log(err);
            });
 
            btSerial.on('data', function(buffer) {
                console.log(buffer.toString('utf-8'));
            });
        }, function () {
            console.log('cannot connect');
        });
 
        // close the connection when you're ready 
        btSerial.close();
    }, function() {
        console.log('found nothing');
    });
});
 
btSerial.inquire();
```

## Decode & Encode music data (for transfer to Bluetooth headset)

* [npm module wav-decoder](https://www.npmjs.com/package/wav-decoder)
* [npm module wav-encoder](https://www.npmjs.com/package/wav-encoder)


[:paperclip: code](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/tree/js-engine-test/code/engine-test/server-bluetooth-3dAudio)
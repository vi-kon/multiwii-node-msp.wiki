# Server

The server can listen for multiple client connection. After first successful connection new `Device` instance is created. During connection server polling client for actual data (`status`, `rawImu`, `rc`, `rawGps`, `compGps`, `attitude`, `altitude` and `analog`). The polling interval is continuous.

**Note**: Device can handle maximum 255 commands simultaneously.

### Sample code

```javascript
var TcpServer = require('multiwii-msp').TcpServer;

// Create new TCP server on 3002 port and enable logging
var server = new TcpServer(3002, true);

// Register device's first connection
server.on('register', function (key, device) {
    
    // Register device's open event
    device.on('open', function () {
        // Do something
    });
    
    // Register device's update event
    device.on('update', function (data) {
        // Do something
    });
    
    // Register device's close event
    device.on('close', function () {
        // Do something
    });
});
```

## Device

Device instance describe each MultiWii board. It has multiple methods that represent commands. The command can grouped in three groups:

* **getter** - The getter commands return data from flight controller. The syntax is `{command name}(options, callback)`, where `options` and `callback` are only optional parameters. 
  * The `options` parameter is object of available options.
  * If `callback` parameter is not set, then command will execute synchronously otherwise, will execute as async call and result will pass to the callback function. The `callback` format is standard nodeJs callback, `function(error, response){}`.

* **setter** - The setter command send some data to the flight controller. The syntax is `{command name}(dataObject, options, callback)`, where `dataObject` is object that contains data for each command. The `dataObject` structure depends on individual command. The `options` and `callback` arguments are same as above.

* **special** - The special commands no need parameters or return data from flight controller. The syntax is same as getters `{command name}(options, callback)`.

In the following examples the `ident` command are used.

### Sync and async command calls

```javascript
// Synchronous way
var ident = device.ident();
// Do something with ident

// or

// Asynchronous way
device.ident({}, function (error, ident) {
    // Do something with ident
});
```

### Priority call

You can call command in priority order. Queue on clients side send commands to serial port in order which are commands are in queue. The priority call put command to the beginning of queue, so command is executed nearly immediately. 

```javascript
// Send command as priority
var ident = device.ident({
  prior: true
});
```

**Note**: Default command calls are put on end of the queue.

### Use cache

Commands response can stored in cache. It useful for example at `boxNames`, `pidNames` or `ident` commands, where response only change if flight control was changed. If response not found in cache, then command get it from flight controller, save to cache and return as response or add to callback.

```javascript
// Get response from cache
var ident = device.ident({
  cache: true
});
```


# Client

The client try connect to server. After connection is established, then client is waiting for data over TCP and send response, what received from MultiWii via serial port. If connection is lost then client try to reconnect to server.

```javascript
var TcpClient = require('multiwii-msp').TcpClient;

// Create new client to connect to server via 192.168.0.1:3002 port,
// connect to serial pot via /dev/ttyAMA0 with 115200 baud rate and
// enable logging
var client = new TcpClient('192.168.0.1', 3002, '/dev/ttyAMA0', 115200, true);
```
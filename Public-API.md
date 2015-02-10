The library api documentation should be something like this.

# TcpServer

Tcp server inherits from node's [EventEmitter](http://nodejs.org/api/events.html#events_class_events_eventemitter).

## Methods

### TcpServer

This is object's constructor.

**Parameters**

Type      | Parameter | Description
----------|-----------|------------------------------
`int`     | `port`    | Port number to listen
`boolean` | `log`     | Console log is enabled or not

**Example**

```javascript
var server = new TcpServer(3002, true);
```

### getDevice

Get device by key

**Parameters**

Type     | Parameter | Description
---------|-----------|------------------------------
`string` | `key`     | Device key

**Returns**

Returns `null` if device not found otherwise `Device`.

**Example**

```javascript
var device = server.getDevice('192.168.1.1:3005');
```

### hasDevice

Check if device exists with key

**Parameters**

Type     | Parameter | Description
---------|-----------|------------------------------
`string` | `key`     | Device key

**Returns**

Returns  `true` if device with key exists, otherwise `false`. 

**Example**

```javascript
var exists = server.hasDevice('192.168.1.1:3005');
```

### listDevices

List all devices registered by server.

**Returns**

Returns  `object` with `key`-`Device` pairs.

**Example**

```javascript
var devices = server.listDevices();

devices[key].ident(); // if device exists with "key"
```

## Events

### register

The register event fires when new client first time connected. It means if client reconnecting then this event not fires.

**Event parameters**

Type     | Parameter | Description
-------- |-----------|-------------------------------------------
`string` | `key`     | Newly connected device identifier
`Device` | `device`  | Device instance for newly connected device

**Example**

```javascript
server.on('register', function (key, device) {
    // Do something
}
```
# In-band protocol
The in-band WebRTC subprotocol that CL5 utilizes is defined as `clomega` (`RTCDataChannel.protocol` property). All messages are JSON-encoded and follow a similar schema to CL5's signaling spec: 
```js
{
	opcode: string, // See in-band opcodes
	payload: any, // Message data
        recipient: string, // Peer ULID.
	listener: string, // Optional, use to keep track of in-band replies
}
```

## Disclaimers
Due to the peer-to-peer nature of WebRTC, each connected peer will function as a message relay. Some messages may need to traverse between multiple clients to transmit your message. **Unless if you know what you are doing, it is not recommended that you send any sensitive or confidential data.**

`TODO: consider public-key encryption?`

## Global messages
```js
{
	opcode: "gdata",
	payload: { ... }, // Message data
}
```

## Private messages
`TODO: consider public-key encryption?`
```js
{
	opcode: "pdata",
	payload: { ... }, // Message data
        recipient: string, // Peer ULID
}
```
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

## Security concerns
By default, CL5 is a peer-to-peer protocol. It is not wise to trust peers for sensitive data (e.g. private messages). To solve this, CL5 implements RSA or ECC/ECDH public-key cryptography. Upon connection, both peers will generate public key strings and share them. From there, they can safely communicate with each other, even if messages require relaying.  

`TODO: magic`

## Global messages
```js
{
	opcode: "gdata",
	payload: { ... }, // Message data
}
```

## Private messages
```js
{
	opcode: "pdata",
	payload: { ... }, // Message data
}
```
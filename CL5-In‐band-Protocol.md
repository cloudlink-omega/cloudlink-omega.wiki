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

## `PKEY`
`PKEY` is a unicast or broadcast packet that allows peers to anticipate encrypted private messages.
Once a public key is sent, it is assumed that future secure message payloads from your peer will be encrypted.

```js
{
	opcode: "PKEY",
	payload: {
		algo: string, // "ECC" or "RSA"
		key: string, // Public key string.
	},
	origin: string, // Your client ID, auto-provided by the extension
	recipient: string, // Assumed broadcast if not specified.
}
```

## `G_MSG`
`G_MSG` is an implied insecure broadcast message, intended for sharing messages to all peers.
```js
{
	opcode: "G_MSG",
	payload: { ... }, // Message data
}
```

## `P_MSG`
`P_MSG` is an implied secure unicast message, intended for sending messages to specific peers. If `PKEY` has been received, the payload should be decrypted by your session's private key.

```js
{
	opcode: "P_MSG",
	payload: { ... }, // Message data
	origin: string, // Your client ID, auto-provided by the extension
	recipient: string, // Assumed broadcast if not specified.
}
```

### `V_OFFER`, `V_ANSWER`, `V_ICE` format
These commands will share a similar format, and are implied secure unicast messages. When sending a message, you must specify `recipient`, as well as provide your `origin`. Providing `PKEY` before sending any of these is **required for security**.

```js
{
	opcode: "V_OFFER", // or V_ANSWER or V_ICE
	payload: { . . . }, // Insert your Voice SDP offer/answer or Voice ICE candidate here
	recipient: string, // Must be a valid ULID
	origin: string, // Your client ID, auto-provided by the extension.
}
```

## Opcodes
`opcode` is a string that represents one of the following message states:

| Opcode | Description |
|--------|-------------|
| PKEY | Public key for payload encryption. |
| G_MSG | An implied multicast message. |
| P_MSG | An implied unicast message. |
| RING | Request to open a voice chat. |
| PICKUP | Accept an incoming voice chat. |
| HANGUP | Reject an incoming voice chat / gracefully close voice chat. |
| V_OFFER | Relay a voice chat SDP offer to a peer. |
| V_ANSWER | Relay a voice chat SDP answer to a peer. |
| V_ICE | Relay voice chat ICE candidates to a peer. |
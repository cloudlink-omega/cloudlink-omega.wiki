# In-band protocol
The in-band WebRTC data channel subprotocol that CL5 utilizes is defined as `clomega` (`RTCDataChannel.protocol` property). All messages are JSON-encoded and follow a similar schema to CL5's signaling spec: 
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
Once a public key is sent, it is expected that all secure message payloads are encrypted.

For secure message encryption, CL5 utilizes ECDH-P256-AES-GCM cryptography. Public keys are based on SPKI-BASE64.

```js
{
	opcode: "PKEY",
	payload: { ... }, // ECDH P-256 algo, base64-encoded SPKI public key.
	origin: string, // Your client ID, auto-provided by the extension
	recipient: string, // Assumed broadcast if not specified.
}
```

## `DISCOVER`
`DISCOVER` is sent from the host to other peers in the event that a lobby has multiple peers. After DISCOVER is sent, the recipient peer will use the host to relay `D_OFFER`, `D_ANSWER`, and `D_ICE`.
```js
{
	opcode: "DISCOVER",
	payload: {
		user: string, // Peer username
		id: string, // Peer ID
		pubkey: string, // Peer public key (PKEY must be set beforehand or DISCOVER won't work)
	},
	origin: string, // Your client ID, auto-provided by the extension
	recipient: string, // Required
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

## `G_VAR`
`G_VAR` is an implied insecure broadcast message, intended for sharing variables to all peers.
```js
{
	opcode: "G_VAR",
	payload: {
		name: string,
		data: { ... },
	},
}
```

## `G_LIST`
`G_LIST` is an implied insecure broadcast message, intended for sharing networked lists to all peers.
```js
{
	opcode: "G_LIST",
	payload: {
		name: string,
		data: [...],
	},
}
```

## `P_MSG`
`P_MSG` is an implied secure unicast message, intended for sending messages to specific peers. **Providing `PKEY` before sending this message is required for security.**

```js
{
	opcode: "P_MSG",
	payload: { ... }, // Should be encrypted with peer's public key, decrypted by the peer's private key.
	origin: string, // Your client ID, auto-provided by the extension
	recipient: string, // Required
}
```

## `P_VAR`
`P_VAR` is an implied secure unicast message, intended for sending variables to specific peers. **Providing `PKEY` before sending this message is required for security.**

```js
{
	opcode: "P_VAR",
	payload: {
		name: string,
		data: { ... },
	}, // Should be encrypted with peer's public key, decrypted by the peer's private key.
	origin: string, // Your client ID, auto-provided by the extension
	recipient: string, // Required
}
```

## `P_LIST`
`P_LIST` is an implied secure unicast message, intended for sending networked lists to specific peers. **Providing `PKEY` before sending this message is required for security.**

```js
{
	opcode: "P_LIST",
	payload: {
		name: string,
		data: [ ... ],
	}, // Should be encrypted with peer's public key, decrypted by the peer's private key.
	origin: string, // Your client ID, auto-provided by the extension
	recipient: string, // Required
}
```

## `V_OFFER`, `V_ANSWER`, `V_ICE`, `D_OFFER`, `D_ANSWER`, `D_ICE`
These commands will share a similar format, and are implied secure unicast messages. When sending a message, you must specify `recipient`, as well as provide your `origin`. **Providing `PKEY` before sending any of these is required for security.**

`V_OFFER`, `V_ANSWER`, `V_ICE` - Used for voice chat signaling.
`D_OFFER`, `D_ANSWER`, `D_ICE` - Used for DISCOVER.

```js
{
	opcode: "V_OFFER",
	payload: { ... }, // Insert your encrypted Voice SDP offer/answer or Voice ICE candidate here. 
	recipient: string, // Must be a valid ULID
	origin: string, // Your client ID, auto-provided by the extension.
}
```

## Opcodes
`opcode` is a string that represents one of the following message states:

| Opcode | Description |
|--------|-------------|
| PKEY | Public key for payload encryption. |
| DISCOVER | Used to make a peer aware of other peers in a lobby. |
| G_MSG | An implied insecure multicast message. |
| G_VAR | An implied insecure multicast variable. |
| G_LIST | An implied insecure multicast networked list. |
| P_MSG | An implied secure unicast message. |
| P_VAR | An implied secure unicast variable. |
| P_LIST | An implied secure unicast networked list. |
| RING | Request to open a voice chat. |
| PICKUP | Accept an incoming voice chat. |
| HANGUP | Reject an incoming voice chat / gracefully close voice chat. |
| V_OFFER | Relay a voice chat SDP offer to a peer. |
| V_ANSWER | Relay a voice chat SDP answer to a peer. |
| V_ICE | Relay voice chat ICE candidates to a peer. |
| D_OFFER | Relay a DISCOVER SDP offer to a peer. |
| D_ANSWER | Relay a DISCOVER SDP answer to a peer. |
| D_ICE | Relay DISCOVER ICE candidates to a peer. |
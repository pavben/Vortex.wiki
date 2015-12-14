Work in progress.

```
S = Sharer
C = Client/Receiver
```

On connection establishment:

S -> C
```
[Server's public key]
```

Client verifies that the server's public key matches the SHA1 hash in the share code.

C -> S (simultaneously)
```
[Client's public key]
```

S -> C
```
[Server-generated AES key encrypted with Client's public key][32 securely random bytes (will be the IV)]
```

Now both know the AES key. If the client lied about their public key (no reason to, but anyway), it will abort by protocol failure in the next steps.

Everything is AES-encrypted from this point forward.

C -> S
```
[Share key]
```

Server verifies that the share key literally matches.


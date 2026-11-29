https://blog.cloudflare.com/rfc-8446-aka-tls-1-3/
TLS is a successor to SSL

The term "SSL" is still being used, e.g: openssl (open-source project that implements TLS, libcrypto, and a command line tool with the same name)

"SSL certificate" = the typical X.509 certificate used with TLS

TLS 1.2 required two round trips, 1.3 only one.

### Handshake

**ClientHello**, client sends in plaintext:
- random val;
- supported versions + cipher suites;
- supported key exchange groups (= agreed math setting, which curve + what starting point, both client and server must use same one) and signature algorithms (for authentication - what signatures the client can verify - e.g: ecdsa, ed25519);
- `key_share` = one or more ephemeral ECDHE public keys, guessed in advance (as in, the client guesses the key exchange group and sends a key for it), which is what (potentially!) saves the round trip;
  
  ECDHE = Elliptic Curve Diffie-Hellman Ephemeral
  public starting point G on the curve
  client, server random private number: a, b
  public keys (sent): A=a\*G, B=b\*G
  shared secret (computed): a\*B, b\*A
  an eavesdropper sees A, B but cannot infer a, b
- SNI (Server Name Indication) - optional e.g: client wants the hostname `shop.example.com`
- ALPN (Application-Layer Protocol Negotiation) - what protocol runs inside TLS (e.g: HTTP/2 or 1.1);

**ServerHello**, server sends in plaintext:
- random value (helps making the session unique)
- chosen version (TLS 1.3);
- the chosen cipher suite;
- the server's `key_share` (its ECDHE public key);
- `HelloRetryRequest` - if client offered no usable key share

Also sends the following, but encrypted:
- `Certificate` - server's certificate chain
- `CertificateVerify` - signature over the handshake transcript hash, proving possession of private key;
- `CertificateRequest` - optional, asks the client to authenticate
- `EncryptedExtensions` - negotiated settings, e.g: ALPN
- `Finished` - an HMAC of the transcript, proving the server has the session keys and saw the same messages;
  
  HMAC = server signs the transcript hash with its private key;

**Client checks**
Client checks:
- certificate chains to trusted root, hostname, date;
- the signature and the MAC;
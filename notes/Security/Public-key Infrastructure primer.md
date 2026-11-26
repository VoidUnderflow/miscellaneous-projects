PKC :
- Generate private - public key pair. Keep private key... private.
- Use private key to sign some stuff.
- Anyone can use the public key with the signed stuff to check that you own the private key (crypto magic)

PKI
Actors:
- Server: wants to be identified by the client.
- Registration authority = RA: (optional) - checks identity for the CA
- Intermediate certificates: 
	- CAs issue an intermediate root & signs it with its root's private key;
	- CAs then use the intermediate root certificate's private key to sign and issue end user SSL certificates;
	- This leads to a chain of certificates. Common for a server to send leaf + intermediate certificates. Client needs to already own a collection of root certificates.
- Root certificate: see above. Private key for it is usually kept offline.
- Client: just wants to see some cat videos on Instagram.

Objects:
- CSR = Certificate Signing Request. Server sends its public key + requested identity, signed by its private key.
- Certificate (probably X.509, see https://crypto.stackexchange.com/questions/12666/are-there-other-digital-certificate-formats-than-x-509). Contains:
	- signed part (`tbsCertificate`): serial, issuer, validity dates (not earlier than, not later than), subject, subject's public key, extensions (e.g: domains);
	- signature algorithm;
	- issuer's signature;
- Trust store: root certificates, preinstalled on the client.

Operations:
- Issuing a certificate:
	- Server generates a key pair.
	- Server sends a CSR.
	- RA/CA checks identity or domain control (JJK reference?)
	- CA generates the cert (builds the part-to-be-signed and signs it with its private key)
	- Public TLS certificates are usually logged to a Certificate Transparency (CT) log (e.g: https://letsencrypt.org/docs/ct-logs/)
	- Server "installs" the certificate (aka just.. saves it somewhere and keeps the private key safe - e.g: TPM? HSM, etc.)
- Client connects to server (TLS 1.3):
	- Both sides exchange temp keys & derive session keys.
	- Server sends its certificate chain and signs the handshake with its private key.
	- Client verifies: server public key => handshake signature, intermediate CA's public key => server certificate, ..., root public key from root store checks intermediate certificate;
	- Once all this certificate stuff is resolved, check the boring stuff - domain, dates, revocation(?! -> URL to a list, download it and check if the certificate's been revoked).
- Signature check (implicitly done above, some crypto magic).
- Many other fun things, like: renewal, revocation, trust store updates, cross-signing (old root signs new root, so the certificate works on an old device as well), root key leak.
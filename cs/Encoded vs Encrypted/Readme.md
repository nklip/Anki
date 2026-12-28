# Encoded vs Encrypted

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**Encoding** changes how data is represented for storage or transmission. **Encryption** keeps the contents private. Anyone can decode Base64, but decryption requires the right key.

Mia emails Leo the meeting location, `Room 7`. Can someone who copies the email read the room number? Would Leo notice if someone changed it to `Room 8`?

1. [What Base64 changes](#1-what-base64-changes)
2. [Who can read the message](#2-who-can-read-the-message)
3. [What a signature verifies](#3-what-a-signature-verifies)

## 1. What Base64 changes

How can a mail app send a photo through a system that only accepts text? **Base64** represents any sequence of bytes as printable characters.

Each full group of three bytes becomes four characters. In Mia's six-byte message, `Roo` becomes `Um9v` and `m 7` becomes `bSA3`. Put them together and you get `Um9vbSA3`.

Anyone can reverse the conversion in Python.

```python
from base64 import b64decode

data = b64decode("Um9vbSA3")
print(data.decode())  # Room 7
```

`b64decode` recovers the bytes. Then `data.decode()` reads them as text. For a photo, you'd give the recovered bytes to an image viewer instead.

## 2. Who can read the message

Mia wants the location to stay private even if someone copies the email. That's **confidentiality**. An encryption algorithm uses a **key** to turn the original data (**plaintext**) into encrypted bytes (**ciphertext**).

- With **symmetric encryption**, Mia encrypts and Leo decrypts with the same secret key. They need a safe way to share it.
- With **asymmetric encryption**, Leo shares a **public key** and keeps a matching **private key** secret. Mia checks that the public key belongs to Leo and uses it to encrypt. Leo decrypts with his private key.

**Hybrid encryption** combines the two. Mia's app encrypts the message with a fresh symmetric key and protects that key with Leo's public key. Leo's private key recovers the symmetric key, which decrypts the message.

### Can a message be both encoded and encrypted?

Yes. Mia's app can Base64-encode the ciphertext for email. Read down each column. On the left, decoding gives you the bytes of `Room 7`. On the right, the same operation gives you ciphertext.

![base64-and-ciphertext.svg](images/base64-and-ciphertext.svg)

## 3. What a signature verifies

Anyone can encrypt a message with Leo's public key. How can Leo check that Mia signed this one?

Mia signs `Room 7` with her private signing key using an algorithm such as Ed25519. The result is a **digital signature**, a separate value tied to those exact bytes.

Leo checks the message and signature with **Mia's public key**. A certificate from a trusted authority can help him confirm that the key belongs to Mia.

If someone changes `Room 7` to `Room 8`, the original signature fails verification. Signing alone leaves the room number visible. Mia can also encrypt the signed message to keep it private.

Compare the results on the right of each row. Decoding and decryption recover data. Signature verification returns **valid** or **invalid**.

![encoded-encrypted-signed.svg](images/encoded-encrypted-signed.svg)

## Check your understanding

1. A password appears in a log as Base64. Who can recover it?

   <details>
   <summary>Answer</summary>

   Anyone who can read the log. The decoding rules are public.

   </details>

2. Leo decodes an attachment and gets unreadable bytes. Does that prove it was encrypted?

   <details>
   <summary>Answer</summary>

   No. An ordinary photo can also look like nonsense when read as text.

   </details>

3. Whose public key does Mia use to encrypt? Whose does Leo use to verify?

   <details>
   <summary>Answer</summary>

   Mia encrypts with Leo's public key. Leo verifies with Mia's.

   </details>

4. Mia's signature on `Room 7` is valid. Does that mean the room is booked?

   <details>
   <summary>Answer</summary>

   No. Leo can check that Mia signed those words. She could still have made a mistake.

   </details>

# Sources

- [RFC 4648, §§4, 8 and 12 — Base64, hexadecimal notation and confidentiality](https://www.rfc-editor.org/rfc/rfc4648.html)
- [Python standard library — Base64 decoding](https://docs.python.org/3/library/base64.html) and [interpreting bytes as text](https://docs.python.org/3/library/stdtypes.html#bytes.decode)
- [NIST glossary — Encryption](https://csrc.nist.gov/glossary/term/encryption) and [symmetric keys](https://csrc.nist.gov/glossary/term/symmetric_key)
- [Google Tink — Hybrid encryption and sender authentication](https://developers.google.com/tink/hybrid)
- [RFC 8551, §§3.3 and 3.7 — Base64 in encrypted email and combining signatures with encryption](https://www.rfc-editor.org/rfc/rfc8551.html#section-3.3)
- [FIPS 186-5, §3 — Signing, verification and how a public key identifies a signer](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf)
- [NIST glossary — What a digital signature protects](https://csrc.nist.gov/glossary/term/digital_signature)
- [RFC 8032, §5.1 — Ed25519 signing and verification](https://www.rfc-editor.org/rfc/rfc8032.html#section-5.1)

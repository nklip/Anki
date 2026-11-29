# AES

<sub>[Back to Computer Science](../Readme.md#content)</sub>

The **Advanced Encryption Standard (AES)** is a **symmetric block cipher**. It uses a secret key to turn 16 bytes of original data (**plaintext**) into 16 bytes of encrypted data (**ciphertext**). The same key lets the recipient decrypt the block and recover the original bytes.

## What does the 256 in AES-256 mean?

It gives the **key length in bits**. AES keys can be 128, 192, or 256 bits long. The **block size stays at 128 bits (16 bytes)** for all three. Each square below represents one byte. In AES-256, the key is twice as long as a data block.

![Byte lengths of one AES block and the three keys (aes-block-and-key-sizes.svg)](images/aes-block-and-key-sizes.svg)

To encrypt a whole message, software uses AES in a **mode of operation**. For example, AES in Galois/Counter Mode (AES-GCM) also produces a tag that the recipient can check to detect changes to the message.

## Is AES still used today?

Yes. The U.S. National Institute of Standards and Technology still approves AES for encrypting new data.

- **Web browsing.** When your browser connects to a website using Transport Layer Security (TLS) 1.3, the two can agree to use AES-GCM. It then protects the requests and responses as they travel across the network.
- **Laptop storage.** Windows BitLocker uses AES by default to encrypt a drive. This helps protect your files if someone removes the drive from a lost laptop.
- **Cloud storage.** By default, Amazon S3 encrypts each newly uploaded object with AES-GCM and a 256-bit key before storing it.

## How do Java and Python use AES?

Suppose a notes app encrypts a note before saving it. Each encryption with the same key needs a unique **nonce** (typically 12 bytes). The app can store the nonce with the ciphertext and tag. To read the note, it uses the original key and nonce. Both examples print `Meet at noon` after verifying the tag.

### Java

Java's standard library generates the nonce when the cipher is initialized for encryption. `getParameters()` captures it along with the tag length.

```java
import java.security.AlgorithmParameters;
import javax.crypto.Cipher;
import javax.crypto.KeyGenerator;
import javax.crypto.SecretKey;
import static java.nio.charset.StandardCharsets.UTF_8;

class Note {
    public static void main(String[] args) throws Exception {
        KeyGenerator keyGen = KeyGenerator.getInstance("AES");
        keyGen.init(128);
        SecretKey key = keyGen.generateKey();

        Cipher cipher = Cipher.getInstance("AES/GCM/NoPadding");
        cipher.init(Cipher.ENCRYPT_MODE, key);
        AlgorithmParameters parameters = cipher.getParameters();
        byte[] encrypted = cipher.doFinal("Meet at noon".getBytes(UTF_8));

        cipher.init(Cipher.DECRYPT_MODE, key, parameters);
        byte[] recovered = cipher.doFinal(encrypted);
        System.out.println(new String(recovered, UTF_8)); // Prints "Meet at noon"
    }
}
```

### Python

Install the `cryptography` package with `python -m pip install cryptography`. Here, `None` means there is no extra data to authenticate alongside the note.

```python
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

key = AESGCM.generate_key(bit_length=128)
cipher = AESGCM(key)
nonce = os.urandom(12)

encrypted = cipher.encrypt(nonce, b"Meet at noon", None)
recovered = cipher.decrypt(nonce, encrypted, None)
print(recovered.decode("utf-8"))  # Prints "Meet at noon"
```

# Sources

- [NIST FIPS 197 — Advanced Encryption Standard (AES)](https://csrc.nist.gov/pubs/fips/197/final)
- [NIST SP 800-38D — Galois/Counter Mode (GCM)](https://csrc.nist.gov/pubs/sp/800/38/d/final)
- [NIST — Approved block ciphers](https://csrc.nist.gov/projects/block-cipher-techniques)
- [IETF RFC 9846 — TLS 1.3 encryption options](https://www.rfc-editor.org/rfc/rfc9846.html#section-9.1)
- [Microsoft — BitLocker drive encryption and device protection](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/)
- [AWS — Default encryption for objects in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html)
- [Oracle Java API — Cipher and AES-GCM](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/javax/crypto/Cipher.html)
- [Python cryptography — AESGCM encryption and decryption](https://cryptography.io/en/stable/hazmat/primitives/aead/#cryptography.hazmat.primitives.ciphers.aead.AESGCM)

# CTF Writeup: Heartbleed 

## Challenge Overview

- **Objective:** Recover an RSA Private Key from raw memory dumps and decrypt a captured flag.
- **Context:** This challenge simulates a Heartbleed-style memory leak, where a server unintentionally leaked chunks of its working memory (RAM) containing sensitive cryptographic material.

---

## Phase 1: Reconnaissance

The provided dataset consisted of several binary memory dumps (`capture_01.bin` through `capture_06.bin`) and an encrypted flag (`flag.enc`). The first step was to locate the private key within the leaked memory.

Using `grep`, I searched all memory dumps for PEM headers:

```bash
grep -a "BEGIN " capture_*.bin
```
<img width="1687" height="914" alt="grep-output" src="https://github.com/user-attachments/assets/72c6c995-a7e6-4391-a06a-295004e50fa8" />

The search revealed that the RSA private key appeared in multiple memory dumps, which is expected because leaked memory regions often overlap.

---

## Phase 2: Key Extraction

To inspect the memory dump in a readable format, I used the `strings` utility:

```bash
strings capture_03.bin | less
```
<img width="1101" height="831" alt="String-output" src="https://github.com/user-attachments/assets/8e869e60-9038-49f2-b0a1-e2f96e8dd544" />


Within the output, I located the complete RSA private key block.

I copied everything from:

```text
-----BEGIN RSA PRIVATE KEY-----
```

to

```text
-----END RSA PRIVATE KEY-----
```

and saved it into a new file named:

```text
priv.pem
```

This file contained the recovered RSA private key extracted directly from leaked memory.

---

## Phase 3: Decryption

With the private key recovered, I attempted to decrypt the encrypted flag.

### Initial Attempt

```bash
openssl pkeyutl -decrypt -inkey priv.pem -in flag.enc -out decrypted.bin
```

The output consisted of unreadable binary characters instead of plaintext.

To verify the output, I checked its file type:

```bash
file decrypted.bin
```

The result confirmed that the decrypted data was not plain text.

---

## Troubleshooting

The failed output suggested that the encryption padding used by the challenge differed from OpenSSL's default settings.

Instead of the legacy PKCS#1 v1.5 padding, the challenge used **RSA-OAEP (Optimal Asymmetric Encryption Padding)**.

I retried the decryption with the correct padding option:

```bash
openssl pkeyutl \
-decrypt \
-inkey priv.pem \
-in flag.enc \
-pkeyopt rsa_padding_mode:oaep \
-out decrypted_oaep.bin
```

---

## Final Result

Displaying the decrypted file:

```bash
openssl pkeyutl -decrypt -inkey priv.pem -in flag.enc -pkeyopt rsa_padding_mode:oaep -out decrypted_oaep.bin
cat decrypted_oaep.bin
```

Successfully revealed the flag:

```text
ThunderCipher{h34rtbl33d_l3aks_m3m0ry_n0t_ju5t_byt3s}
```
<img width="1888" height="299" alt="final" src="https://github.com/user-attachments/assets/1890ec68-b05b-43e4-a5c4-2e0382c39212" />


---

# Remediation & Takeaways

## Root Cause

The Heartbleed vulnerability occurred because the TLS Heartbeat implementation failed to validate the payload length supplied by the client.

An attacker could claim a much larger payload than was actually sent, causing the server to return extra memory contents.

Those leaked memory regions could contain:

- Private keys
- User credentials
- Session cookies
- Other sensitive information

---

## What I Learned

- How Heartbleed leaks process memory.
- How to locate PEM-formatted RSA keys inside raw binary memory dumps.
- Using `grep` and `strings` for memory analysis.
- Recovering an RSA private key from leaked memory.
- Understanding why incorrect RSA padding produces unusable output.
- Using RSA-OAEP padding with OpenSSL to successfully decrypt encrypted data.

---

## Tools Used

- Linux
- grep
- strings
- OpenSSL
- file

---

## Flag

```text
ThunderCipher{h34rtbl33d_l3aks_m3m0ry_n0t_ju5t_byt3s}
```

# CTF Write-up

## Technical Summary
The challenge involved a multi-layered investigation starting from a disguised PNG file and ending with whitespace steganography.

## Tools Used
* **Static Analysis:** `strings`
* **Forensic Extraction:** `binwalk`
* **Decoding/Cryptography:** CyberChef, Cipher Identifier
* **Steganography:** Image steganography extraction tools, Whitespace Decoder

## Attack Path
1. **SBT.png:** Identified as a ZIP container via `strings` and `binwalk`. Extracted `message.png`.
2. **message.png:** Acted as a carrier for a hidden text payload.
3. **URL Decode:** Processed the initial payload to handle percent-encoding.
4. **ROT-47:** Deciphered the output (ASCII85 was ruled out).
5. **Base32 Crockford:** Decoded the alphanumeric layer.
6. **Reverse:** Strings were reversed following scenario hints ("reverse discrimination").
7. **Base64:** Final standard decoding to reveal the file content.
8. **Whitespace Steganography:** Extracted the flag from invisible space/tab patterns in the final file.

## Conclusion
The flag was successfully retrieved after peeling back 8 layers of obfuscation.


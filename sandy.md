# Huntress CTF - SANDY Malware Analysis Writeup

## Challenge Overview
**Challenge:** SANDY  
**Category:** Malware Analysis  
**Description:** 
> My friend Sandy is really into cryptocurrencies! She's been trying to get me into it too, so she showed me a lot of Chrome extensions I could add to manage my wallets. Once I got everything sent up, she gave me this cool program! She says it adds better protection so my wallets can't get messed with by hackers. Sandy wouldn't lie to me, would she...? Sandy is the best!

## Executive Summary
SANDY is a malicious AutoIt-compiled executable disguised as cryptocurrency wallet protection software. The malware is actually an information stealer that targets cryptocurrency wallet browser extensions and exfiltrates sensitive data.

## Technical Analysis

### Initial Analysis
The file `SANDY.exe` was identified as:
- **Format:** PE32 executable (GUI) 
- **Packed:** UPX compressed
- **Type:** AutoIt v3 compiled script

### Unpacking Process
```bash
# Unpack UPX compression
upx -d SANDY.exe
# Result: SANDY_unpacked.exe
```

### AutoIt Script Extraction
Using `autoit-ripper` to extract the embedded AutoIt script:
```bash
autoit-ripper SANDY_unpacked.exe extracted_autoit
```

### Malware Components Analysis

#### 1. **Obfuscation Techniques**
The malware employed multiple layers of obfuscation:
- Variable name randomization
- Encoded strings
- Multiple base64 encoding layers
- AES encryption with derived keys
- GZIP compression

#### 2. **PowerShell Payload Decryption**
The AutoIt script contained a heavily obfuscated PowerShell payload that used:
- **Key Derivation:** RFC2898 (PBKDF2) with salt
- **Encryption:** AES-256-CBC
- **Keys:** 
  - `eeJsXD3VT2a7iFMF`
  - `4QK0Zm3Qri61BgF8` 
  - `AGAuSHwl7pZo1uQL`
- **IV:** `qGCve1NYklJH6BIV`
- **Salt:** `nBYiV2b8wVrdqsCY`

#### 3. **Malicious Configuration**
After decoding all layers, the malware configuration revealed:

**Targeted Browser Extensions:**
- **Chrome Extensions:**
  - Guild-C, Saturn-C, Terra-C, Harmony-C, Kardia-C, Pali-C, BoltX-C, Liquality-C, XDEFI-C, Nami-C, MaiarDEFI-C, TempleTezos-C, XMRpt-C
- **Edge Extensions:**
  - Metamask-E, Metamask-EE, Coinomi-E
- **Brave Extensions:**
  - Metamask-B, MEWcx-B, Coin98-B, Binance-B, Jaxx-B, Coinbase-B

## The Flag Discovery

During analysis of the decoded malware configuration, the flag was found embedded as one of the target paths:

```json
{
  "name": "Flag",
  "path": "flag{27768419fd176648b335aa92b8d2dab2}"
}
```

**Flag:** `flag{27768419fd176648b335aa92b8d2dab2}`

 **AutoIt Script:** `script.au3`

### Behavioral Indicators
- Creates PowerShell processes with encoded commands
- Accesses browser user data directories
- Targets specific cryptocurrency wallet extensions
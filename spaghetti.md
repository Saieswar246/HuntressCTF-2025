# Writeup — *spaghetti* (Malware CTF)

## Summary

This challenge contained an obfuscated PowerShell-based malware sample inside `spaghetti.zip`. The sample read an encoded blob from a local file `AYGIW.tmp` (via the variable `MainFileSettings`) and also referenced a remote paste (expired). The payload is decoded via two custom routines:

* `HombaAmigo()` — turns a `%`/`~` encoded string into bytes (hex-style) and returns raw bytes.
* `FonatozQZ()` — converts a string of `0`/`1` bits into ASCII (8-bit chunks).

Using only static/safe analysis (no execution of untrusted code), we decoded the embedded payload and extracted the flag.


## Files

* `spaghetti` — the PowerShell text file (script).
* `AYGIW.tmp` — the encoded “main file” read by the script (`$MainFileSettings`).
* `decoded_payload.txt` — result of decoding `AYGIW.tmp` (this turned out to be a PE binary).
* The script also referenced a remote paste (expired) — not required for the challenge.

---

## Static analysis overview (what the script does)

Key findings from the PowerShell script:

* It defines:

  * `FonatozQZ($monoTXtak)`: reads binary digits (8 bits each) and returns ASCII text (binary → ASCII).
  * `HombaAmigo($IN)`: replaces `~` → `000`, `%` → `4`, then parses 2-char chunks as hex to bytes.
* Reads `AYGIW.tmp` into `$MainFileSettings`.
* Decodes `$MainFileSettings` with `HombaAmigo()` (this is where the flag is encoded).
* In other places it decodes long `~`/`%` strings via `.Replace('~','0').Replace('%','1')` and passes them to `FonatozQZ()` to produce PowerShell code; that code disables logging/AMSI and patches `AmsiScanBuffer` (typical antivirus/analysis evasion).
* The paste URL referenced in the script is expired and not necessary.

Conclusion: the flag is stored inside the main encoded blob read from `AYGIW.tmp` and other two flags arein decoded strings from `FonatozQZ()` calls.

---


### 1. Locate the main encoded data

Open the spaghetti file and note where it reads the file:

```powershell
$currentDirectory = Get-Location
$fileName = "AYGIW.tmp"
$filePath = Join-Path -Path $currentDirectory -ChildPath $fileName
$MainFileSettings = Get-Content -Path $filePath
```

So `AYGIW.tmp` contains the encoded payload.

### 2. Implement `HombaAmigo()` in Python and decode `AYGIW.tmp`

A faithful, safe Python implementation (reads `AYGIW.tmp` and writes decoded bytes to `decoded_payload.txt`):

```python
# decode_mainfile_to_file.py
from pathlib import Path

def homba_amigo(input_str):
    # mimic PowerShell replacements
    runrbt = input_str.replace('~', '000').replace('%', '4').replace('WT', '00')
    # Build bytes: every 2 characters interpreted as hex
    bytes_out = bytearray()
    for i in range(0, len(runrbt), 2):
        chunk = runrbt[i:i+2]
        if len(chunk) == 2:
            try:
                bytes_out.append(int(chunk, 16))
            except ValueError:
                # non-hex chunk: skip
                pass
    return bytes(bytes_out)

file_path = Path('./AYGIW.tmp')
data = file_path.read_text().strip()
decoded = homba_amigo(data)
Path('./decoded_payload.txt').write_bytes(decoded)
print("Saved decoded_payload.txt")
```

Run:

```bash
python3 decode_mainfile_to_file.py
```

This produced a file (a PE executable).

### 3. Extract readable strings from the decoded PE

Use `strings` to find readable text (look for flag formats):

```bash
strings decoded_payload.txt | grep -i 'flag'  (This is the flag for 'main file')
```

In the decoded `MyOasis4` (decoded binary content was also encoded as binary strings in the PS script), we found a commented line containing HTML-encoded ASCII codes representing the flag.

### 4. Decode `FonatozQZ()` encoded strings

`FonatozQZ()` requires a **binary string**. The script had strings like:

```
~%%%~~%%~... 
```

So convert `~` → `0` and `%` → `1`, then convert every 8 bits into an ASCII character. Example Python to decode those segments:

```python
def fonatozqz(ps_string):
    bin_str = ps_string.replace('~','0').replace('%','1')
    chars = []
    for i in range(0, len(bin_str), 8):
        b = bin_str[i:i+8]
        if len(b) == 8:
            chars.append(chr(int(b,2)))
    return ''.join(chars)
```

Applying this to the `$MyOasis4` string produced the PowerShell text snippet that includes AMSI patches and the commented-out HTML-decoded flag line.

### 5. Extract HTML-encoded text and decode

From the decoded script we observed a commented call:

```
"$([systeM.neT.webUtility]::HtMldECoDE('&#102;&#108;&#97;&#103;...'))"
```

Each `&#NNN;` is an ASCII code. Convert them to characters (simple Python):

```python
s = "&#102;&#108;&#97;&#103;&#123;&#98;..."  # substring found in script
chars = [int(x[2:-1]) for x in s.split(';&#') if x]
flag = ''.join(chr(c) for c in chars)
print(flag)
```


And 'MEMEMAN' flag is clearly visible from decodding the Fonatoz strings
---




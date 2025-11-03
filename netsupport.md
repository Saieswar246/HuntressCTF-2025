# Forensic Writeup — “netsupport” challenge

## Summary / Overview

An unexpected Remote Monitoring & Management (RMM) component was observed in the challenge files. A PowerShell installer script (`netsupport`) contains an embedded numeric byte array which, when reconstructed, yields a ZIP archive hidden in a benign-looking filename `HQz3E9v1.wav`. The ZIP contains at least one component (`download/AudioCapture.dll`) and other artifacts that produced the challenge flag when grepped. The PowerShell script acts as a dropper/installer: it writes the embedded ZIP/WAV to disk and appears designed to extract/load the shipped RMM component.

Verdict: **Definitive dropper → payload relationship** (PowerShell script carries/creates the payload archive and writes it to disk).

---

## Key evidence & findings

1. **PowerShell sentinel / UX strings**

   * Script checks for and creates `%TEMP%\.__init__log` to avoid multiple runs:

     ```powershell
     $lknHlal = Join-Path -Path $env:TEMP -ChildPath '.__init__log'
     if (Test-Path $lknHlal) { Write-Host 'Already executed!'; exit }
     New-Item -Path $lknHlal -ItemType File -Force
     ```
   * User-facing installer strings indicating a faux-install UI:

     * `Installing SecureModule Engine v1.0.0`
     * Progress bar text and `Done.`

2. **Embedded ZIP byte array inside the script**

   * The script contains a PowerShell byte array `@[ ... ]` starting with `80,75,3,4` (bytes for `PK\x03\x04`), showing an embedded ZIP archive.
   * The script assigns a target path: `"$env:USERPROFILE\Documents\HQz3E9v1.wav"` and writes the byte array to that filename. The WAV is used as a carrier for the ZIP.

3. **ZIP contents**

   * Extracted `HQz3E9v1.wav` (written from the numeric array) is a valid ZIP archive. ZIP listing contains entries such as:

     ```
     download/AudioCapture.dll
     (other files under download/)
     ```
   * `AudioCapture.dll` (and any other files inside the zip) were extracted into `carved_zip_contents/` and hashed.

4. **Flag recovery**

   * Searching (`grep`/`strings`) the extracted files revealed the challenge flag.

---

## Reproducible commands (what I ran / you ran)

Run these in the extraction directory to reproduce the analysis:

1. Inspect the script to find the byte array:

```bash
head -n 60 netsupport
# or extract numeric array:
perl -0777 -ne 'print "$1\n" if /\@\(\s*([0-9,\s]+)\s*\)/s' netsupport > bytes.txt
```

2. Write the byte array to a carrier file and inspect:

```bash
# Python quick write
python3 - <<'PY'
nums = open('bytes.txt').read()
nums = [int(x) for x in __import__('re').findall(r'\d+', nums)]
open('HQz3E9v1.wav','wb').write(bytes(nums))
print('Wrote HQz3E9v1.wav')
PY

file HQz3E9v1.wav
hexdump -C HQz3E9v1.wav | head -n 12
```

3. List and extract the ZIP:

```bash
unzip -l HQz3E9v1.wav
unzip HQz3E9v1.wav -d carved_zip_contents
ls -l carved_zip_contents
```

# To locate the flag:
grep -R --binary-files=text -n "flag" carved_zip_contents || true
```




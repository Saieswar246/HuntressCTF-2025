
##  Huntress CTF — *Rust Tickler* (Reverse Engineering)

### **Challenge Prompt**

> Ooooh Rust! AND tickles? Rusty tickles...?

We’re given a Windows PE64 executable named **`rust_tickler`**.
Our goal: reverse-engineer it and recover the hidden flag.

---

## 🧩 Step 1 — Initial Reconnaissance

We start by identifying the file type:

```bash
$ file rust_tickler
rust_tickler: PE32+ executable (console) x86-64, for MS Windows
```

So it’s a **64-bit Windows console binary**, likely compiled from **Rust** (hence the challenge name).

Next, basic binary metadata:

```bash
$ rabin2 -I rust_tickler
```

Key details:

```
arch     x86
bits     64
os       windows
stripped false
dbg_file rust_tickler_1.pdb
```

The binary isn’t stripped — good news! There’s even a PDB reference, suggesting minimal obfuscation.

---

## 🧠 Step 2 — Enumerating Sections and Strings

We check sections to locate readable data:

```bash
$ rabin2 -S rust_tickler
```

and look for any ASCII data:

```bash
$ rabin2 -zz rust_tickler
```

Among the usual imports like `GetSystemTimeAsFileTime`, `IsDebuggerPresent`, etc.,
one string in the `.data` section stood out:

```
7=06*gagg30d03gf2`f5g5dba3c0hhcd2c`4b,
```

This didn’t resemble normal ASCII, base64, or hex — so it was probably **encoded**.

---

## 🔍 Step 3 — Hypothesis: XOR or Shift Encoding

Such gibberish patterns (`letters + digits + symbols`) are commonly XOR or Caesar-encoded.

We hypothesized that the flag was hidden via a **single-byte XOR cipher**, which is common in CTF binaries to lightly obfuscate flags.

---

## 💻 Step 4 — XOR Brute-Force

We brute-forced all 256 XOR keys and checked for printable ASCII results:

```bash
python3 -c '
s="7=06*gagg30d03gf2`f5g5dba3c0hhcd2c`4b,"
for k in range(256):
    dec="".join(chr(ord(c)^k) for c in s)
    if all(32<=ord(x)<127 for x in dec):
        print(k, dec)
'
```

After scanning through the output, **key `81 (0x51)`** revealed a clear flag pattern:

```
81 flag{6066ba5ab67c17d6d530b2a9925c21e3}
```

---

## 🏁 Step 5 — Final Flag

✅ **Flag:**

```
flag{6066ba5ab67c17d6d530b2a9925c21e3}
```

---

## 🔬 Step 6 — Analysis Summary

| Aspect                    | Finding                                                   |
| ------------------------- | --------------------------------------------------------- |
| **Language**              | Rust (compiled to Windows PE)                             |
| **Encoding Type**         | Single-byte XOR with key `0x51`                           |
| **Encoded Data Location** | `.data` section                                           |
| **Decryption Approach**   | Brute-forced all XOR keys; searched for readable ASCII    |
| **Security Insight**      | Shows simple static obfuscation used in compiled binaries |
| **Tools Used**            | `rabin2`, `strings`, `Python`, `file`, `radare2`          |


### 🧾 TL;DR

| Step | Action                  | Tool         | Result                                   |
| ---- | ----------------------- | ------------ | ---------------------------------------- |
| 1    | Inspect binary metadata | `rabin2 -I`  | Confirmed PE64 Rust build                |
| 2    | Dumped ASCII strings    | `rabin2 -zz` | Found suspicious data constant           |
| 3    | Tried XOR brute-force   | `python3`    | Key = 0x51                               |
| 4    | Decoded flag            | -            | `flag{6066ba5ab67c17d6d530b2a9925c21e3}` |


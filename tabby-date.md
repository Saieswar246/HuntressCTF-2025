# Write-up — *Recovering Tabby’s Unsaved Date Note* (HuntressCTF / Forensics challenge)


---

# 1. Scope & Objective

* **Objective:** Find the details of Tabby’s date (time/place) from the provided laptop export.
* **Data available:** Filesystem dump rooted at `C:/Users/Tabby` (copied into `~/Desktop/huntressctf/forensics/C/Users/Tabby`).

---

# 2. Key forensic insight

* Modern Windows Notepad (UWP app) stores **tab/session autosave blobs** under the Notepad package LocalState `TabState` directory:

  ```
  AppData\Local\Packages\Microsoft.WindowsNotepad_8wekyb3d8bbwe\LocalState\TabState\
  ```
* Unsaved notes often persist in these `.bin` files even if the user never clicked “Save.”

---

# 3. Actions performed (commands run)

All commands were run from the extracted user tree (`~/Desktop/huntressctf/forensics/C/Users/Tabby`).

1. List recently modified files (to focus the search):

```bash
find . -type f -mtime -60 -printf '%T+ %p\n' | sort -r | head -n 200
```

2. Noticed many `.bin` files in the Notepad UWP `TabState` folder:

```
.../AppData/Local/Packages/Microsoft.WindowsNotepad_8wekyb3d8bbwe/LocalState/TabState/
```

3. Search all `.bin` files for likely time/place keywords (dates, times, cafe, movie, am/pm):

```bash
for f in *.bin; do
  (strings -a "$f"; strings -el "$f") | egrep -i '([0-1]?[0-9]|2[0-3]):[0-5][0-9]\s*(am|pm)?|at [0-9]{1,2}|tonight|tomorrow|meet|dinner|lunch|cafe|restaurant|cinema|movie|park|mall|date' && echo "== $f ==";
done
```

This highlighted a hit in `2e0dd6b6-ba93-4efc-9fd4-985dad74869a.bin`.

4. Extracted UTF-16LE text from the matched `.bin` (Notepad UWP data often stores UTF-16LE):

```bash
strings -el 2e0dd6b6-ba93-4efc-9fd4-985dad74869a.bin
```

---

# 4. Evidence recovered (relevant excerpt)

```
 Date with Eric!!! 
omggggg i'm sooo excited 
he actually asked me out!!! i can't believe it
Details so i don
t forget:
- when: saturday, sept 14th, 7:00pm
- where: Starbucks on Main Street 
- after maybe movie at the plaza 
btw the wifi at that starbucks is soooo weird,
they told me the password is: flag{xxx}
s sooo cute!!! i wrote it all down just in case i forget lol
t wait!!
```

* **File path:**
  `C:\Users\Tabby\AppData\Local\Packages\Microsoft.WindowsNotepad_8wekyb3d8bbwe\LocalState\TabState\2e0dd6b6-ba93-4efc-9fd4-985dad74869a.bin`

---



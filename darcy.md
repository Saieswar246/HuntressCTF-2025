# Darcy Challenge Writeup

## Challenge Overview
**Challenge:** Darcy  
**Caetegory:** Forensics  
**Description:** Darcy has been using a unique version control system and hid a flag somewhere with her new tool.

## Initial Analysis
When extracting the provided `darcy.tar.gz` file, I discovered a repository structure with numerous hash-named files and a `_darcs` directory. This indicated the use of **Darcs**, a distributed version control system that's less common than Git.

## Investigation Process

### Step 1: Understanding the Repository Structure
The repository contained:
- Numerous files with hash-like names in the root directory
- A `_darcs/` directory containing version control metadata
- Patch files stored in `_darcs/patches/` as gzipped files

### Step 2: Exploring Darcs Specifics
Darcs stores its history as a series of patches rather than snapshots. Key components examined:
- `_darcs/patches/` - Contains all historical patches
- `_darcs/pristine.hashed/` - Stores clean file versions
- `_darcs/inventory` and `_darcs/hashed_inventory` - Track patch sequences

### Step 3: Searching for the Flag
Since the challenge hinted at a hidden flag in the version control history, I focused on examining the patch files:

```bash
# Search for flag pattern in all patches
for patch in _darcs/patches/*; do
    if zcat "$patch" 2>/dev/null | grep -q "flag{"; then
        echo "Found in: $patch"
        zcat "$patch" | grep "flag{"
    fi
done
```

### Step 4: Flag Discovery
The search revealed the flag in patch file:
`_darcs/patches/0000000325-6c91781b18c937ea672f98bafb81e6165f7811a31737c8b2e7f21317816471d7`

The patch contained the text:
`[routine update; details: flag{a0c1e852e1281d134f0ac2b8615183a3}`

## Solution
**Flag:** `flag{a0c1e852e1281d134f0ac2b8615183a3}`


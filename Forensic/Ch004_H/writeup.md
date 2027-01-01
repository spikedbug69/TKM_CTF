# Challenge Writeup Forensic 4 

## Challenge Name : Ghost in the bits

| Field | Details |
|---|---|
| **Category** |  Forensic/Rev |
| **Difficulty** | Hard |
| **Author** | Ajay |

---

## 1. Challenge Description

We recovered a program and the file it produced. Can you work out what it encoded?

**Provided Files:**
- `Ghost_in_bits.tar.gz`

---

## 2. Solution Approach

## Steps
1. Run `file mystery`: a 64-bit ELF, not stripped.
2. Run `./mystery`: it asks for `flag.txt`, so it encodes that file into `output`.
3. Decompile in Ghidra and read `main`, `emit` and `put`.
4. `main` maps each character to its index in `alpha`, then emits an end marker.
5. `emit` looks up `(offset, length)` in `table` and copies those bits from `secret`. This is a variable-length prefix code.
6. `put` packs the bits into bytes (MSB first) and XORs each with `key`. The output byte becomes the next key.
7. To reverse it, XOR each byte with the previous output byte (the first with the initial `key`).
8. Match the bits against the codes until the end marker.
 
## Solver
Save as `solution/solve.py` and run `python3 solution/solve.py` from the challenge folder.
 
```python
#!/usr/bin/env python3
"""Static solver: reads tables from the unstripped ELF. Usage: python3 solution/solve.py"""
import struct
 
elf = open("dist/mystery", "rb").read()
shoff = struct.unpack_from("<Q", elf, 0x28)[0]
shentsize, shnum = struct.unpack_from("<HH", elf, 0x3A)
sections = [struct.unpack_from("<IIQQQQIIQQ", elf, shoff + i * shentsize) for i in range(shnum)]
 
def symbol(name):
    for s in sections:
        if s[1] != 2:  # SHT_SYMTAB
            continue
        strtab = sections[s[6]][4]
        for off in range(s[4], s[4] + s[5], 24):
            n, _, _, idx, value, size = struct.unpack_from("<IBBHQQ", elf, off)
            end = elf.index(b"\0", strtab + n)
            if elf[strtab + n:end].decode().split(".")[0] == name and size:
                sec = sections[idx]
                start = sec[4] + value - sec[3]
                return elf[start:start + size]
    raise SystemExit(f"symbol {name} not found (is the binary stripped?)")
 
alpha = symbol("alpha").rstrip(b"\0").decode()
blob = "".join(f"{b:08b}" for b in symbol("secret"))
table = symbol("table")
codes = {}
for i, (off, length) in enumerate(struct.iter_unpack("<HH", table)):
    codes[blob[off:off + length]] = i
 
key = symbol("key")[0]
bits = ""
for b in open("dist/output", "rb").read():
    bits += f"{b ^ key:08b}"
    key = b
 
out, cur = "", ""
for bit in bits:
    cur += bit
    if cur in codes:
        if codes[cur] == len(alpha):
            break
        out += alpha[codes[cur]]
        cur = ""
print(out)
```

- At last use Enigam Machine to decode `xebdl dzb`
---

## 2. Flag

```text
TKM{1_u5d_B_1k_u}
```

---

## 4. Tools Used

- file
- Ghidra
- cyberchef
- python3

---

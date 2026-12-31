# Challenge Writeup Forensic 3 

## Challenge Name : Calluna’s Needle

| Field | Details |
|---|---|
| **Category** |  Forensic/Crypto |
| **Difficulty** | Medium |
| **Author** | Ajay |

---

## 1. Challenge Description

An old drive from a long-forgotten maker has surfaced. It won’t mount, and its 10 MB look like nothing but noise. Somewhere in that heather lies a single needle. Plenty of things will prick your finger first, so don’t trust every flag you find.

**Provided Files:**
- `challenge.dd`

---

---
 
## Solution 
 
### 1. Inspect the image
 
```bash
file challenge.dd      # reports only "data"
strings -n 8 challenge.dd | grep -E '\.(bak|tmp)'
```
 
The filenames reveal eight gzip streams: `cache_0.tmp` to `cache_4.tmp` and `log_1.bak` to `log_3.bak`.
 
### 2. Rule out the decoys
 
| Decoy | How it decodes | Result |
|---|---|---|
| `cache_*.tmp` | reverse, Base64, ROT47 | `flag{not_this_one_0}` to `_4` |
| Plain string at `0x10840` | Base64, reverse | `TKM{Dnt_B_50rY_B_Btr}` |
 
### 3. Extract the log fragments
 
```bash
s=$(for n in 1 2 3; do
  o=$(grep -abo "log_$n.bak" challenge.dd | cut -d: -f1)
  tail -c +$((o-9)) challenge.dd | zcat 2>/dev/null
done)
echo "$s"              # ==QcDVVaiE0IfBzIfl1KN9DV
```
 
### 4. Decode the layers
 
| Step | Output |
|---|---|
| Reverse, then Base64-decode | `T?M+Y_#0_#A"iUCq` |
| ROT47 | `%n\|Z*0R_0RpQ:&rB` |
| Caesar +12 (letters only) | `%z\|L*0D_0DbC:&dN` |
| ROT47 | `TKM{Y_s0_s3riU5}` |
 
```bash
echo "$s" | rev | base64 -d | tr '!-~' 'P-~!-O' | tr 'A-Za-z' 'M-ZA-Lm-za-l' | tr '!-~' 'P-~!-O'; echo
```

---

## 2. Flag

```text
TKM{Y_s0_s3riU5}
```

---

## 4. Tools Used

- cyberchef
- python idle
- google/wikipedia

---

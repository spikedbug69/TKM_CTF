# Challenge Writeup Forensic 1 

## Challenge Name :Headless

| Field | Details |
|---|---|
| **Category** |  Forensic |
| **Difficulty** | Easy |
| **Author** | Ajay |

---

## 1. Challenge Description

Our intern tried to "clean up" an important image before archiving it. Now nothing will open it, and he swears he only removed the boring part at the top. Can you bring it back and find what it's hiding?

**Provided Files:**
- `challenge`

---

## 2. Solution Approach

### Identify the file

- file challenge returns data.

` xxd challenge | head shows sRGB, gAMA, pHYs and IDAT, so it's a PNG. `

### Find the damage

- The 8-byte signature and the 25-byte IHDR chunk are missing.
### Recover the dimensions

- Join the IDAT data and zlib-decompress it to get 895,371 bytes.
- Each row is 1 + width × 4 bytes, assuming 8-bit RGBA.
- 895371 = 471 × 1901, so height is 471 and width is 475.
- Other factorisations exist, so check that every row starts with a filter byte from 0 to 4 and that the image renders properly.

### Repair the header
- Prepend the signature and a new IHDR (475×471, bit depth 8, colour type 6) with a valid CRC.

### Scan the QR code
- Use the large central code; the three outer squares appear to be distractions.
- Output: 9R3ci9VNx8FZzI3eNtEV

### Decode the string
` echo '9R3ci9VNx8FZzI3eNtEV' | rev | base64 -d `

---

## 2. Flag

```text
TKM{r3d_15_bst}
```

---

## 4. Tools Used

- cyberchef
- terminal

---

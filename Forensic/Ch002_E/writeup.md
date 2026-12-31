# Challenge Writeup Forensic 2

## Challenge Name : Signature Mismatch

| Field | Details |
|---|---|
| **Category** |  Forensic |
| **Difficulty** | Easy |
| **Author** | Ajay |

---

## 1. Challenge Description

Looks like an ordinary document, doesn't it?
But files aren't always what their extensions claim to be.
Something interesting is hiding inside this one. Look beyond what your default PDF reader shows, inspect its structure, and uncover the information hidden on the other side.

**Can you find what you're missing?**

**Provided Files:**
- `U_know_what.pdf`

---

## 2. Solution Approach

### Step 1: Identify the Actual File Format

Use the `file` command:

```bash
file U_know_what.pdf
```

**Expected output:**

```text
PNG image data, 120 x 20, 1-bit grayscale
```

The extension says PDF, but the file begins with a PNG signature.

### Step 2: Extract the PNG

Rename the file:

```bash
mv U_know_what.pdf hidden.png
```

Open it to reveal the first clue.

Alternatively, use:

```bash
binwalk -e U_know_what.pdf
```

### Step 3: Inspect the File Structure

Use:

```bash
strings -a U_know_what.pdf
```

Look for additional file signatures and embedded data.

You should discover that a PDF structure exists after the PNG's `IEND` marker.

### Step 4: Extract the PDF Component

Locate the `%PDF-1.4` signature and extract the PDF portion.

Save it as:

```text
hidden.pdf
```

### Step 5: Extract PDF Text

Use:

```bash
pdftotext hidden.pdf -
```

You will discover:

```text
}uA_gA_s_rus3
```

### Step 6: Investigate the Extracted String

Try reversing the string using Python:

```python
data = "}uA_gA_s_rus3"
print(data[::-1])
```

Continue investigating the transformation and combine the relevant clues to recover the flag.

## 2. Flag

```text
TKM{N_4_tr3sur_s_Ag_Au}
```

---

## 4. Tools Used

- file
- binwalk
- strings
- xxd / hexdump
- pdftotxt
- python

---

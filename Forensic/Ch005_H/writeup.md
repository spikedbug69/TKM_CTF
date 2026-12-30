# Challenge Writeup Forensic 5 

## Challenge Name : Off the Record

| Field | Details |
|---|---|
| **Category** |  Forensic |
| **Difficulty** | Hard |
| **Author** | Ajay |

---

## 1. Challenge Description

A friendly catch-up between two cricketers was captured on the network. It sounds like the usual talk about a coach under fire, but not every line is small talk. Some things only make sense when you look back at them. Find what they really said.

**Provided Files:**
- `lets_catchup.pcap`

---

## 2. Solution Approach

**Step 1: Open the capture.** 

Load `lets_catchup.pcap` in Wireshark and use **Follow → TCP Stream** on both conversations (ports `4444` and `5555`). Pick out the lines that don't read like chat.

**Step 2: Discard the fake flag.** 

Base64-decode `VEtNe3RoaTVfaTVfZmFrM30=` to get `TKM{thi5_i5_fak3}`. This is the decoy.

**Step 3: Decode part 1.** 

Apply ROT47 to `'tE}6acI*K|8` to get `VEtNe24xYzMg`, then Base64-decode it to get `TKM{n1c3`.

**Step 4: Decode part 2.** 

Decrypt `25 76 78` with the Nihilist cipher, using a standard 5×5 square (I/J merged) and key `CRY`:

- The key values are C=13, R=42, Y=54.
- Subtracting gives 12, 34, 24, which reads `BOJ` (24 is I or J).
- Reversed, it becomes `job`.

**Step 5: Decode part 3.** 

Decode `aabbb baaba aabba abbaa aaabb abbaa aabab` with the 24-letter Bacon cipher to get `HTGNDNF`. Reversed, it becomes `FNDNGTH`, which the player has to expand to `f1nd1ng_th3`.

**Step 6: Decode part 4.** 

Base64-decode `X3MzY3IzdH0=` to get `_s3cr3t}`.


---

## 2. Flag

```text
TKM{n1c3_job_f1nd1ng_th3_s3cr3t}
```

---

## 4. Tools Used

- cyberchef
- wireshark

---

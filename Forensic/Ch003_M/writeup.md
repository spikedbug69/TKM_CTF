# Challenge Writeup Forensic 3 

## Challenge Name : Last One Standing

| Field | Details |
|---|---|
| **Category** |  Forensic |
| **Difficulty** | Medium |
| **Author** | Ajay |

---

## 1. Challenge Description

A familiar face from the silver screen spent a decade settling disputes, confronting outlaws, and enforcing his own version of justice. His stories rarely ended with negotiations, and the rules were often written by the man holding the badge. Somewhere among his many pursuits, the answers lie buried in a collection of eighties-era adventures.

**Provided Files:**
- `file.txt`

---

## 2. Solution Approach

### Step 1:

Given a text file which is encoded with reverse and base64

```bash
rev file.txt | base64 -d
```

### Step 2: 

After decoding we get a python script we need to find the keyword
<img width="1015" height="448" alt="image-1" src="https://github.com/user-attachments/assets/7aabcc4d-7b1d-41a8-8a3c-2c819b248065" />


### Step 3: 

based on the description we can know that the keyword is a movie done by clint eastwood in the 80s so finding which movie it is is the keyword  and the keyword is 
"The Dead Pool"
which gives the flag

<img width="293" height="302" alt="image" src="https://github.com/user-attachments/assets/cc10d39d-b5e9-4ba1-a2e0-f7da850b8217" />


---

## 2. Flag

```text
TKM{u_r_g0d_damn_ryt}
```

---

## 4. Tools Used

- cyberchef
- python idle
- google/wikipedia

---

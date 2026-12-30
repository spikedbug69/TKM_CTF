# Challenge Writeup Misc 1 

## Challenge Name : Last One Standing

| Field | Details |
|---|---|
| **Category** |  Misc |
| **Difficulty** | Easy |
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
![alt text](image-1.png)

### Step 3: 

based on the description we can know that the keyword is a movie done by clint eastwood in the 80s so finding which movie it is is the keyword  and the keyword is 
"The Dead Pool"
which gives the flag

![alt text](image.png)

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
# DC-2
# Ex: 02 - Huffman - Shannon_fano
## AIM:
---
Consider a discrete memoryless source with symbols and statistics {0.125, 0.0625, 0.25, 0.0625, 0.125, 0.125, 0.25} for its output. Apply the Huffman and Shannon-Fano to this source. Show that draw the tree diagram, the average codeword length, Entropy, Variance, Redundancy, Efficiency.

## TOOLS REQUIRED:
---
* Python IDE with Numpy and Scipy.

## PROGRAM:
```
#Huffman and Shannon-Fano coding
import numpy as np
import math
L  = 0
hs = 0
p = []
lk = []
n = int(input("Enter the number of Samples : "))
for i in range (n):
    pr = float(input(f"Enter the probability of sample values {i + 1}: "))
    p.append(pr)
for j in range (n):
    l = float(input(f"Enter the length of the sample values {j + 1}: "))
    lk.append(l)
# Avg length of the code word
for k in range (n):
    Avg1 = p[k] * lk[k]
    L = L + Avg1
# Entropy
for k in range (n):
    e = p[k] * math.log(1 / p[k], 2)
    hs = hs + e
hs = round(hs,3)
# Efficiency
eff =  hs / L
eff = round(eff,3)
# Redundancy
red =  round(1 - eff,3)
# Variance
var = 0
for k in range(n):
    var1 = p[k] * (lk[k]-L)**2
    var = var + var1
var = round(var,3)
print(f"Average Codeword Length is : {L}")
print(f"Entropy is : {hs}")
print(f"Efficiency is : {eff}")
print(f"Redudancy is : {red}")
print(f"Variance is : {var}")2
```
## CALCULATION:
<img width="1126" height="1029" alt="WhatsApp Image 2026-05-13 at 11 33 16" src="https://github.com/user-attachments/assets/63d03297-0051-46bf-81f0-eed380c78c03" />
<img width="720" height="1280" alt="WhatsApp Image 2026-05-13 at 11 33 54" src="https://github.com/user-attachments/assets/8743c757-455a-4add-8500-19fb163250a8" />
<img width="773" height="1280" alt="WhatsApp Image 2026-05-13 at 11 34 20" src="https://github.com/user-attachments/assets/fa5965cb-02d6-41f8-946d-2c8ca0383a78" />
<img width="1280" height="925" alt="WhatsApp Image 2026-05-13 at 11 34 33" src="https://github.com/user-attachments/assets/89f405c3-bc2f-4213-b4d1-28e1aff9eeb5" />


## OUTPUT:
--- 
<img width="762" height="692" alt="dc2" src="https://github.com/user-attachments/assets/4ce043c6-6b45-4032-b10d-ceaf5536b8ae" />


## RESULT:
---

The Huffman and Shannon-Fano of the given statistics {} using python are verified.

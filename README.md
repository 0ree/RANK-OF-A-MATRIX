# RANK-OF-A-MATRIX
## Aim:
To write a python program to find the rank of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step 1: 

import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
### Step 2: 

import numpy as np
A = np.array([[1, 2, 3], [3, 6, 9]])
### Step 3: Using the np.linalg.matrix_rank(), we can find the rank of the given matrix.
### Step 4:

rank = np.linalg.matrix_rank(A)
print(rank)
## Program: 
<img width="1282" height="692" alt="image" src="https://github.com/user-attachments/assets/a159103a-bd50-4ba5-9e68-84d1b8097fb5" />

## Output:
<img width="1238" height="158" alt="image" src="https://github.com/user-attachments/assets/74369a57-2018-465f-bd91-988e8a971d73" />

## Result:
Thus the rank for the given matrix is successfully solved by  using a python program.


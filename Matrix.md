```python 
#!/bin/python3

import math
import os
import random
import re
import sys



if __name__ == '__main__':
    nm = [[80,75,85,90,95],[75,80,75,85,100],[80,80,80,90,95]]
#    nm = input().split()

    n = int(str(nm[0]))

    m = int(str(nm[1]))

    matrix = []

    for _ in range(n):
        matrix_item = input()
        matrix.append(matrix_item)
```
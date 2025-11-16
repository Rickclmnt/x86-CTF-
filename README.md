Hi there. Here are full hints and complete solutions for all five emulator challenges, written so you can use them directly while stepping through the emulator.
Everything is tailored to how this custom CPU behaves. 

* The solutions are at the bottom of this file.



---

💾 Challenge 1: Hidden Memory Flag

Goal:
Read the value located in memory at address 0x10 (decimal 16) and print it.

• Hint 1
Memory access uses brackets:

MOV AX, [16]

This loads memory into AX.

• Hint 2
PRINT AX outputs AX.



---

💾 Challenge 2: Conditional Jump

Goal:
Print 1 if memory equals 99, otherwise print 0.

• Hint 1
Memory address 0x20 is decimal 32.
So access it with [32].

• Hint 2
CMP AX,99 sets ZF=1 if equal.
JE LABEL jumps only if ZF=1.

• Hint 3
You need two branches: TRUE and FALSE.



---

💾 Challenge 3: Loop Sum

Goal:
Sum memory values at addresses 0x30, 0x31, 0x32.

• Hint 1
0x30 → decimal 48
0x31 → decimal 49
0x32 → decimal 50

•Hint 2
You can’t use loops (this mini CPU doesn’t have a DEC/JNZ pattern).
So you manually read each one.

•Hint 3
Initialize AX = 0 before adding.



---

💾 Challenge 4: Stack Function

Goal:
Call a function that returns the value in memory.

• Hint 1
0x40 = decimal 64.

• Hint 2
A CALL does this internally:

pushes next instruction onto stack

jumps to label

• Hint 3
Inside the function:

MOV AX, [64]
RET



---

💾 Challenge 5: Arithmetic Puzzle

Goal:
Add memory + memory.

• Hint 1
0x50 = decimal 80
0x51 = decimal 81

• Hint 2
You can add a memory operand directly:

ADD AX, [81]

• Hint 3
Make sure AX starts as the first value.


---



Here are the solutions to the puzzles in case you give up :]



✅ Challenge 1:
Full solution

MOV AX, [16]
PRINT AX



✅ Challenge 2:
Full solution 

MOV AX, [32]
CMP AX, 99
JE FLAG

MOV AX, 0
PRINT AX
JMP END

FLAG:
MOV AX, 1
PRINT AX

END:



✅ Challenge 3:
Full Solution

MOV AX, 0

MOV BX, [48]
ADD AX, BX

MOV BX, [49]
ADD AX, BX

MOV BX, [50]
ADD AX, BX

PRINT AX



✅ Challenge 4:
Full Solution

CALL FUNC
PRINT AX
JMP END

FUNC:
MOV AX, [64]
RET

END:



✅ Challenge 5:
Full Solution

MOV AX, [80]
ADD AX, [81]
PRINT AX

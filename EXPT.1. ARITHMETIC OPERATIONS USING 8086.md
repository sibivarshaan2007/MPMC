# Arithmetic-operation-using-8086
# 8086 Assembly Language Programs for Arithmetic Operations

## AIM

To write and execute Assembly Language Programs to perform arithmetic operations for the 8086 microprocessor.

---

## APPARATUS REQUIRED

* Personal Computer with MASM Software

---

## 1. ADDITION

#### Algorithm

1. Initialize memory location in HL register.
2. Store 1st data.
3. Increment HL to enter 2nd data.
4. Move 2nd number to accumulator.
5. Decrement HL.
6. Add value in memory with accumulator.
7. Store result.
8. Stop.


## FLOW CHART
<img width="707" height="1024" alt="image" src="https://github.com/user-attachments/assets/b5a7062d-e294-47cd-9683-a40de25e82de" />


#### Program

```asm
CODE SEGMENT
ASSUME CS:CODE, DS:CODE
ORG 1000H

MOV CL, 00H
MOV AX, 1234H
MOV BX, 1234H
ADD AX, BX
JNC L1
INC CL

L1: MOV SI, 1200H
    MOV [SI], AX
    MOV [SI+2], CL
    MOV AH, 4CH
    INT 21H

CODE ENDS
END
```

#### Output Table

| MEMORY LOCATION (INPUT) | MEMORY LOCATION (OUTPUT) |
| ----------------------- | ------------------------ |
|       1200              |      68                  |
|       1201              |      24                  |

#### Manual Calculations

![WhatsApp Image 2026-02-09 at 11 47 18 AM](https://github.com/user-attachments/assets/60462a57-a7b8-43e0-9ed0-2dbc37a6604d)


---

## OUTPUT IMAGE FROM MASM SOFTWARE
<img width="647" height="427" alt="add" src="https://github.com/user-attachments/assets/605833e3-ae13-4fae-8934-4fe5596d3478" />


## 2. SUBTRACTION

#### Algorithm

1. Initialize memory and store 1st data.
2. Increment to get 2nd data.
3. Move 2nd data to accumulator.
4. Subtract memory content.
5. Store result.

## FLOWCHART

<img width="578" height="797" alt="image" src="https://github.com/user-attachments/assets/564c3c7a-33ce-4a1c-8920-beb5c24b9b47" />


#### Program
```asm
CODE SEGMENT
ASSUME CS:CODE, DS:CODE
ORG 1000H

    MOV CL, 00H
    MOV AX, 1234H
    MOV BX, 1234H
    SUB AX, BX
    JNC L1
    INC CL

L1: MOV SI, 1200H
    MOV [SI], AX
    MOV [SI+2], CL
    MOV AH, 4CH
    INT 21H

CODE ENDS
END

```


#### Output Table

| MEMORY LOCATION (INPUT) | MEMORY LOCATION (OUTPUT) |
| -----1200---------------| --------00-------------  |
|      1201               |         00               |

#### Manual Calculations

![WhatsApp Image 2026-02-09 at 11 47 17 AM](https://github.com/user-attachments/assets/59542489-8101-4e42-a3d7-ff7737557cb8)


---


## OUTPUT SCREEN FROM MASM SOFTWARE
<img width="641" height="429" alt="sub" src="https://github.com/user-attachments/assets/f3e0c3d1-42c4-4c0c-9c2c-661a4a9e83fd" />


## 3. MULTIPLICATION

#### Algorithm

1. Initialize memory and store operands.
2. Move operands to registers.
3. Multiply.
4. Store result.

##FLOWCHART

<img width="569" height="906" alt="image" src="https://github.com/user-attachments/assets/88be88ff-2896-4a88-b73d-84ccffd2fcf9" />



#### Program

```asm
CODE SEGMENT
ASSUME CS:CODE, DS:CODE
ORG 1000H

MOV DX, 0000H
MOV AX, 1234H
MOV BX, 1234H
MUL BX
MOV SI, 1200H
MOV [SI], AX
MOV [SI+02H], DX
MOV AH, 4CH
INT 21H

CODE ENDS
END
```

#### Output Table

| MEMORY LOCATION (INPUT) | MEMORY LOCATION (OUTPUT) |
| -----1200---------------| --------01-------------- |
|      1201               |         00               |

#### Manual Calculations

![WhatsApp Image 2026-02-09 at 11 47 19 AM (1)](https://github.com/user-attachments/assets/ab39dd26-ddb3-4b08-83f1-1a6618f3905e)


---

## OUTPUT SCREEN FROM MASM SOFTWARE
<img width="650" height="441" alt="mul" src="https://github.com/user-attachments/assets/e844fbfe-470f-4f90-864c-adc1898dfdb0" />


## 4. DIVISION

#### Algorithm

1. Load memory location of operands.
2. Perform division.
3. Store result.

   ## FLOWCHART
<img width="1065" height="802" alt="image" src="https://github.com/user-attachments/assets/25b4a483-0d42-494b-8639-1af3ea17191b" />


#### Program

```asm
CODE SEGMENT
ASSUME CS:CODE, DS:CODE
ORG 1000H

MOV DX, 0000H
MOV AX, 1234H
MOV BX, 1234H
DIV BX
MOV SI, 1200H
MOV [SI], AX
MOV [SI+02H], DX
MOV AH, 4CH
INT 21H

CODE ENDS
END
```

#### Output Table

| MEMORY LOCATION (INPUT) | MEMORY LOCATION (OUTPUT) |
| -------1200------------ | --------01-------------- |
|        1201             |         00               |

#### Manual Calculations

<img width="1600" height="1573" alt="image" src="https://github.com/user-attachments/assets/78bcd50a-651e-4c08-a162-89d68b017287" />

---
## OUTPUT FROM MASM SOFTWARE

<img width="640" height="423" alt="div" src="https://github.com/user-attachments/assets/229a050f-509f-438a-a613-dc2f4a11ba71" />



## RESULT

Thus, the Assembly Language Programs for 8086 to perform arithmetic operations (Addition, Subtraction, Multiplication, and Division) using both direct and indirect methods were successfully written and executed using MASM.


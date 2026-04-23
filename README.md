# 🔧 STM32 APSR Flag Demonstration (Bare-Metal)

This project demonstrates how to **observe and analyze APSR (Application Program Status Register) flags** using the STM32F103C8T6 microcontroller through **bare-metal programming and inline assembly**.

---

## 🎯 Objectives

* Perform **arithmetic operations** and observe flags:

  * **N (Negative)**
  * **Z (Zero)**
  * **C (Carry)**
  * **V (Overflow)**
* Perform **logical operations**:

  * AND, OR, XOR
* Demonstrate **saturation operation**:

  * Observe **Q flag**
* Read PSR using:

  * `MRS` instruction
* Control flags using:

  * `MSR` instruction
* Visualize results using **LED (PC13)**

---

## 🧠 APSR Flag Overview

| Flag | Bit Position | Description                   |
| ---- | ------------ | ----------------------------- |
| N    | 31           | Set if result is negative     |
| Z    | 30           | Set if result is zero         |
| C    | 29           | Set if carry/borrow occurs    |
| V    | 28           | Set if signed overflow occurs |
| Q    | 27           | Set if saturation occurs      |

---

## ⚙️ Hardware Used

* STM32F103C8T6 (Blue Pill)
* On-board LED (PC13)
* ST-Link Programmer

---

## 💻 Software Used

* STM32CubeIDE
* ARM GCC Compiler

---

## 🚀 How It Works

### 1. GPIO Setup

* Enable clock for GPIOC
* Configure **PC13 as output**
* LED is **active LOW**

---

### 2. Flag Generation

#### 🔴 Negative (N)

```c
a = 5;
b = -6;
```

#### 🟢 Zero (Z)

```c
a = 5;
b = -5;
```

#### 🟡 Carry (C)

```c
a = 0xFFFFFFFF;
b = 1;
```

#### 🔵 Overflow (V)

```c
a = 2147483647;
b = 1;
```

#### 🟠 Saturation (Q)

```c
SSAT result, #8, value;
```

---

### 3. Logical Operations

```c
a = 0x0F;
b = 0xF0;

// ANDS → Z flag
// ORRS → N flag
// EORS → N flag
```

---

### 4. Reading PSR

```c
__asm volatile ("MRS %0, xPSR" : "=r"(psr_value));
```

---

### 5. Checking Flags

```c
for (int i = 27; i <= 31; i++) {
    if (psr_value & (1 << i)) {
        // LED indication
    }
}
```

---

## 💡 Key Concepts

* Only **flag-setting instructions** update APSR
* PSR is **overwritten by last instruction**
* **Q flag is sticky**
* Logical operations affect only **N and Z**
* LED is used for **visual/debug indication**

---

## 📂 Project Structure

```
Core/
Drivers/
STM32xxxx.ioc
main.c
README.md
```

---

## ▶️ How to Run

1. Open project in STM32CubeIDE
2. Build the project
3. Flash to STM32 board
4. Observe LED or use debug mode

---

## ⚠️ Notes

* Delay needed for visible blinking
* Debug mode can skip delay
* Always clear APSR before new test:

```c
__asm volatile ("MSR APSR_nzcvq, %0" : : "r"(0) : "cc");
```

---

## 📘 Learning Outcome

* Understand ARM Cortex-M3 flags
* Learn inline assembly in C
* Work with low-level registers
* Analyze PSR behavior

---

## 👨‍💻 Author

**Md. Mahim Babu**  
Dept. of Computer Science and Engineering  
University of Rajshahi  
📧 mahimbabu111111@gmail.com  
📱 01799884594

---

## ⭐ Support

If this project helped you, consider giving it a ⭐ on GitHub.

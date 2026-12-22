
# Arbitrary Precision Calculator (APC)

## 📌 Project Overview

The Arbitrary Precision Calculator (APC) is a command-line calculator developed in C that performs arithmetic operations on very large numbers beyond the limits of standard integer data types.

This project uses a **Doubly Linked List (DLL)** data structure to store and process individual digits of large numbers.

## 🚀 Features

- Addition of large numbers
- Subtraction of large numbers
- Multiplication of large numbers
- Division of large numbers
- Supports positive and negative numbers
- Handles numbers with different lengths
- Removes unnecessary leading zeros
- Checks for division by zero

## 🛠️ Technologies Used

- Programming Language: C
- Data Structure: Doubly Linked List
- Memory Management: Dynamic Memory Allocation
- Concepts: Pointers, Structures, Functions, Command-Line Arguments

## 📂 Project Structure

```text
APC/
│
├── main.c
├── apc.h
├── apc.c
├── addition.c
├── subtraction.c
├── multiplication.c
├── division.c
└── README.md
```

## ⚙️ Compilation

Compile the project using GCC:

```bash
gcc main.c apc.c addition.c subtraction.c multiplication.c division.c -o apc
```

## ▶️ Execution

Run the program:

```bash
./apc 123456789 + 987654321
```

### Sample Output

```text
Operand 1 : 123456789
Operand 2 : 987654321
Operator  : +

Operation : ADDITION(+)

Result : 1111111110
```

### Other Examples

**Subtraction**
```bash
./apc 1000 - 250
```

**Multiplication**
```bash
./apc 123 x 45
```

**Division**
```bash
./apc 1000 / 25
```

## 🧠 Concepts Learned

- Doubly Linked Lists
- Dynamic Memory Allocation
- Pointer Manipulation
- Command-Line Argument Handling
- Arithmetic Algorithms
- Modular Programming in C
- Code Debugging and Testing

## 🎯 Learning Outcome

Through this project, I gained practical experience in implementing arithmetic operations using linked lists and improved my understanding of pointers, dynamic memory allocation, and data structures in C.

## 👨‍💻 Author

Vivek Ramesh Bhalerao

Electronics and Telecommunication Engineering Graduate

Interested in Embedded Systems and C Programming.
```

## Step 2: Prepare your project folder

Before uploading, check that your folder contains:

- All `.c` files
- `apc.h`
- `README.md`

Avoid uploading compiled executables such as `a.out` or `apc`.

## Step 3: Create a GitHub repository

1. Open [GitHub](https://github.com?utm_source=chatgpt.com).
2. Click **New Repository**.
3. Repository name: `Arbitrary-Precision-Calculator`.
4. Description: `Arbitrary Precision Calculator using Doubly Linked List in C`.
5. Select **Public**.
6. Click **Create Repository**.

## Step 4: Upload using Git

Open your terminal inside the APC project folder and execute:

```bash
git init
git add .
git commit -m "Initial commit: Arbitrary Precision Calculator"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

Replace `YOUR_GITHUB_REPOSITORY_URL` with your repository's URL.

---

**Let's do this one step at a time.** First, tell me: have you already created a GitHub repository for this project, or are we starting from scratch?

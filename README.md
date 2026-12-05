# 4-Bit Binary Calculator (ALU)

## Project Overview
A 4-bit Binary Calculator is a digital electronic system designed to perform arithmetic operations on binary numbers. It operates on two 4-bit inputs, A and B, and uses digital logic circuits to perform addition and subtraction.

This project demonstrates the practical application of Boolean algebra, logic gates, and combinational circuits.

## Objectives
- To understand the working of a 4-bit binary calculator.
- To understand the application of logic gates and adders.
- To implement binary addition and subtraction.
- To understand the basic structure and working of an Arithmetic Logic Unit (ALU).

## Components Required
- **XOR Gate:** Produces 1 when its inputs differ and is used to invert the second operand.
- **AND Gate:** Helps implement carry-generation logic.
- **OR Gate:** Combines carry-generation conditions.
- **Half Adder:** Adds two binary bits and generates sum and carry.
- **Full Adder:** Adds two input bits and an incoming carry.
- **NOT Gate:** Inverts the input bit and supports the two's-complement subtraction process.

## Working Principle

The calculator works with two 4-bit binary inputs, A and B.

1. **Input:** Two 4-bit binary numbers are provided through input switches.
2. **Operation Selection:** A control bit selects addition or subtraction.
3. **Addition:** The circuit directly adds A and B using full adders.
4. **Subtraction:** XOR gates invert B, and a carry-in of 1 is added to perform two's-complement subtraction.
5. **Processing:** The adder circuit processes the binary inputs and generates the result.
6. **Output:** The result is displayed in binary, with carry-out handled where necessary.

## ALU Structure

The 4-bit ALU consists of two main units:

### 1. Arithmetic Unit
- Addition (A + B)
- Subtraction (A - B)

### 2. Logic Unit
- AND
- OR

## Applications
- CPUs, microcontrollers, and calculators.
- Automotive systems.
- Networking devices.
- Video and image processing.

## Learning Outcomes
Through this project, we explored:
- Digital logic gates and their applications.
- Binary arithmetic operations.
- Half adders and full adders.
- Two's-complement subtraction.
- The basic working and structure of an ALU.

## Project Presentation
The `DELD Project.pptx` file contains the project presentation, including the concept, components, processing block structure, working principle, and applications.

## Academic Details
**Course:** Digital Electronics and Logic Design (DELD)  
**Year:** First Year B.Tech  
**Branch:** Computer Science and Engineering (Software Engineering)

---

**Project:** 4-Bit Binary Calculator (ALU)

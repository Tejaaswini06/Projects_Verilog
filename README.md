# Ideal Vending Machine Using Mealy Model (Verilog HDL)

## Introduction
This project implements an **Ideal Vending Machine** using the **Mealy State Machine model** in **Verilog HDL**.  
The machine dispenses a product priced at **₹15** based on the coins inserted (₹5 and ₹10).  
It demonstrates how finite state machines can be designed and simulated using Verilog.

## Objective
To design and simulate a vending machine that:
- Accepts ₹5 and ₹10 coins.
- Dispenses a product worth ₹15.
- Returns the balance amount if overpaid or incomplete transaction.

## Working Principle
The system is based on a **Mealy model**, where the output depends on both the **current state** and the **input**.

### Accepted Coins
| Coin | Input Code |
|------|-------------|
| ₹5   | 01          |
| ₹10  | 10          |

### Product Price
- ₹15

## State Transitions
### From S0 (0 Rs)
- Insert ₹5 → Move to S1  
- Insert ₹10 → Move to S2  
- No input → Stay in S0

### From S1 (5 Rs)
- Insert ₹5 → Move to S2  
- Insert ₹10 → Product dispensed, no change (returns to S0)  
- No input → Return ₹5, go to S0

### From S2 (10 Rs)
- Insert ₹5 → Product dispensed, no change (go to S0)  
- Insert ₹10 → Product dispensed, ₹5 change (go to S0)  
- No input → Return ₹10, go to S0

### Cases Verified
1. Insert ₹5 + ₹5 + ₹5 → Product dispensed ✅  
2. Insert ₹5 + ₹10 → Product dispensed ✅  
3. Insert ₹10 + ₹10 → Product + ₹5 change ✅  
4. Insert ₹5 only → ₹5 returned ✅  
5. Insert ₹10 only → ₹10 returned ✅

## Key Learnings
- Designing finite state machines using Mealy model.
- Implementing sequential logic in Verilog HDL.
- Simulating and analyzing outputs using waveform viewers.
- Understanding change return logic in vending systems.



## License
This project is open-source and free to use for educational and learning p

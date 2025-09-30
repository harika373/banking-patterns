# Banking Application with Design Patterns

## 📌 Project Overview
This project demonstrates the use of **Behavioral Design Patterns** in a banking application using **Object-Oriented Programming (OOP) concepts**.  
The three patterns implemented are:

1. **Observer Pattern** – Customers automatically receive notifications about balance updates, deposits, and withdrawals.
2. **Strategy Pattern** – Interest calculation is handled by applying different strategies depending on account type:
   - Savings Account
   - Fixed Deposit Account
   - Current Account
3. **Command Pattern** – Banking operations (deposit, withdraw, transfer) are modeled as commands with the ability to **undo transactions**.

---

## 🎯 Objectives
- Apply **Encapsulation, Inheritance, Polymorphism, and Abstraction** in real-world software.
- Implement **Observer, Strategy, and Command** design patterns.
- Practice **Git & GitHub workflow** with commits, branching, and merging.
- Build **modular, flexible, and scalable software**.

---

## 🏗️ Project Structure
banking-patterns/
│
├── banking_app.py # Main source code (Observer, Strategy, Command implementations)
├── README.md # Project documentation
└── .gitignore # (Optional) Ignore Python cache/venv files

---

## ⚙️ How to Run the Project
### 1. Clone the Repository
```bash
git clone https://github.com/harika373/banking-patterns.git
cd banking-patterns
2. Run the Application

Make sure you have Python 3.x installed.
Run:
python banking_app.py

🖥️ Expected Output
When you run the program, you should see output like this:

yaml
Copy code
--- Executing Deposit Command ---
Notification for Alice: Deposited 200. New balance: 1200
Notification for Bob: Deposited 200. New balance: 1200

--- Executing Withdraw Command ---
Notification for Alice: Withdrew 150. New balance: 1050
Notification for Bob: Withdrew 150. New balance: 1050

--- Executing Transfer Command ---
Notification for Alice: Withdrew 300. New balance: 750
Notification for Bob: Withdrew 300. New balance: 750
Notification for Bob: Deposited 300. New balance: 800

--- Calculating Interest ---
Notification for Alice: Interest calculated: 30.0
Notification for Bob: Interest calculated: 48.0

--- Undo Transfer Command ---
Notification for Bob: Withdrew 300. New balance: 500
Notification for Alice: Deposited 300. New balance: 1050

--- Undo Withdraw Command ---
Notification for Alice: Deposited 150. New balance: 1200
Notification for Bob: Deposited 150. New balance: 1200

--- Undo Deposit Command ---
Notification for Alice: Withdrew 200. New balance: 1000
Notification for Bob: Withdrew 200. New balance: 1000

📚 Design Patterns Used
🔔 Observer Pattern
BankAccount → Subject

Customer → Observer
Whenever the account balance changes, all subscribed customers are notified.

🧮 Strategy Pattern
InterestCalculationStrategy → Strategy Interface

SavingsInterest, FixedDepositInterest, CurrentAccountInterest → Concrete Strategies
Each account type calculates interest differently.

📝 Command Pattern
Command (execute, undo) → Interface

DepositCommand, WithdrawCommand, TransferCommand → Concrete Commands

Invoker → Simulated UI (main function)

Receiver → BankAccount (performs actual operations)
Commands encapsulate banking actions and allow undo functionality.

🛠️ GitHub Workflow
main branch → stable code.

feature/* branches → for Observer, Strategy, and Command implementations.

Pull Requests used to merge changes.

✅ Outcomes
Learned how OOP principles map to real-world software.

Implemented Observer, Strategy, and Command patterns in a Banking Application.

Practiced GitHub workflow for collaboration and deployment.


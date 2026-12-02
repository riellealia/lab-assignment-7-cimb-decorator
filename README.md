# Lab Assignment 7: CIMB Decorator Pattern

## Problem Statement

CIMB is a digital bank that offers GSave and UpSave savings accounts. As with a typical Savings Account, it contains accountNumber, accountName, and a balance for that account.

The typical savings account offers an interest rate of 1%. The benefits of the typical savings account is the same with the "Standard Savings Account" as compared to other banks.

The GSave account offers an interest rate of 2.5%. Benefits include the "Standard Savings Account" plus access to "GCash transfer".

The UpSave account offers the highest interest rate of 4.0%. Benefits include the "Standard Savings Account" plus "with Insurance".

Develop a decorator pattern approach that will implement the given UML diagram.

The content of your `Cimb.java` should ONLY contain the provided main method codes with the exception of inserting your own package name. The sample in `src/Cimb.java` follows that required structure.

### Required method behavior

- `showAccountType()` returns `"Savings Account"`, `"GSave"` or `"UpSave"`.
- `getInterestRate()` returns 1% for Savings Account, 2.5% for GSave, and 4.0% for UpSave.
- `getBalance()` returns the balance of the account set.
- `showBenefits()` returns `"Standard Savings Account"` for Savings Account, that benefit plus `"GCash transfer"` for GSave, and that benefit plus `"With Insurance"` for UpSave.
- `computeBalanceWithInterest()` returns the balance plus interest based on the account's interest rate.
- `showInfo()` returns the account number, account name, and balance.

`BankAcountDecorator` must be an interface. Follow the instructions; do not insert other methods except those stated in the diagram (setters and getters are allowed).

## UML Class Diagram

```mermaid
classDiagram
    direction TB

    class BankAccount {
        <<interface>>
        +showAccountType() String
        +getInterestRate() double
        +getBalance() double
        +showBenefits() String
        +computeBalanceWithInterest() double
        +showInfo() String
    }

    class SavingsAccount {
        -accountNumber int
        -accountName String
        -balance double
        +setAccountNumber(int) void
        +getAccountNumber() int
        +setAccountName(String) void
        +getAccountName() String
        +setBalance(double) void
        +getBalance() double
    }

    class BankAcountDecorator {
        <<interface>>
    }

    class GSave {
        -account BankAccount
        +GSave(BankAccount)
    }

    class UpSave {
        -account BankAccount
        +UpSave(BankAccount)
    }

    BankAccount <|.. SavingsAccount
    BankAccount <|.. BankAcountDecorator
    BankAcountDecorator <|.. GSave
    BankAcountDecorator <|.. UpSave
    GSave o-- BankAccount : wraps
    UpSave o-- BankAccount : wraps
```

The interface spelling `BankAcountDecorator` follows the assignment document.
The Mermaid source is also saved as [`uml-class-diagram.mmd`](uml-class-diagram.mmd).

## Project Structure

```text
src/
��� BankAccount.java
��� BankAcountDecorator.java
��� SavingsAccount.java
��� GSave.java
��� UpSave.java
��� Cimb.java
```

## Run

From this directory, compile and run with Java 21 or a compatible JDK:

```bash
javac -d out src/*.java
java -cp out Cimb
```

The sample `Cimb.java` follows the required main-method structure from the assignment. The account decorator classes add the GSave and UpSave behavior around a `SavingsAccount`.


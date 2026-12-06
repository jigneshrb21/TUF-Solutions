# [Practice (Attributes and Methods)](https://takeuforward.org/practice/design/practice-attributes-and-methods?category=introduction-to-oops&source=oops)

![Difficulty: Unspecified](https://img.shields.io/badge/Difficulty-Unspecified-6b7280?style=for-the-badge)

---

## 📝 Problem Statement

Design a class **BankAccount** with the following specification :

**Attributes** :

- *accountNumber* (string) : Represents the account number of the user's account
- *balance* (double) : Represents the balance of the account

**Constructor** :

- Implement a *parameterised constructor* to have the accountNumber and balance initialised while creating the object.

**Methods** :

- *deposit* (double amount) : It adds the amount to the balance of the user's account.
- *withdraw* (double amount) : It deducts the money (amount) from the balance. If the balance is insufficient then print "Insufficient funds!" and do not change the original amount.
- *displayDetails* () : It displays the accountNumber and balance of the account.

Refer the sample examples for understanding the output format.

**Note** :

Use the exact output format given in example with matching case and whitespaces else may face wrong answers.

Use the name convention for classes and methods as given in the IDE commented code or the problem statement to avoid the compilation error.

All outputs should always be displayed with exactly 2 decimal places.

### Example 1:

**Input:** accountNumber = "9662375274869" , balance = 8655 , addBalance = 5854 , withdrawBalance = 9437

**Output:**

Account Number : 9662375274869

Balance : 5072.00

**Explanation:**

- The object of the class BankAccount is created using the parameterised constructor, with accountNumber and balance passed as arguments.
- Then, the deposit() method is called with addBalance.
- Next, the withdraw() method is called with withdrawBalance. The withdrawal amount is 9437 and the current balance is 14509, so the amount can be withdrawn.
- Finally, the displayDetails() method is called to display the account number and remaining balance.

### Example 2:

**Input:** accountNumber = "9662375274869" , balance = 8655 , addBalance = 10, withdrawBalance = 9437

**Output:**

Insufficient funds!

Account Number : 9662375274869

Balance : 8665.00

**Explanation:**

- The object of the class BankAccount is created using the parameterised constructor, with accountNumber and balance passed as arguments.
- Then, the deposit() method is called with addBalance.
- Next, the withdraw() method is called with withdrawBalance. The withdrawal amount is 9437 and the current balance is 8665, so the amount cannot be withdrawn and "Insufficient funds!" is printed.
- Finally, the displayDetails() method is called to display the account number and unchanged balance.

Still unsure what the problem is asking ?

Let’s go through a few more examples, step by step, to make it clearer.

### Constraints

- 1 <= amount <= 10^5

---

## 💡 Complexity Analysis

- **Time Complexity:** $\mathcal{O}(N)$
- **Space Complexity:** $\mathcal{O}(1)$

---

<p align="center">
  Generated with ❤️ by <a href="https://github.com/Arora-Sir">Mohit Arora</a> &nbsp;|&nbsp; Practice on <a href="https://takeuforward.org/pricing?affiliate=arorasir">TakeUForward (TUF+)</a> &nbsp;|&nbsp; ⭐ <a href="https://github.com/Arora-Sir/TUFHub">Star TUFHub on GitHub</a>
</p>

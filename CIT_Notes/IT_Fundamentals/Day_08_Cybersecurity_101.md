# IT Fundamentals - Day 8: Cybersecurity 101

Welcome to Day 8. Now that we understand how computers and networks work, it's time to learn how to protect them. **Cybersecurity** is the practice of defending computers, servers, mobile devices, electronic systems, networks, and data from malicious attacks.

---

### **Part 1: The Goal of Cybersecurity - The CIA Triad**

In cybersecurity, professionals measure everything against a model called the **CIA Triad**. It represents the three primary goals of keeping information safe.

1.  **Confidentiality (Keeping secrets):** This principle is about ensuring that data is only accessed by authorized people. A breach of confidentiality is when someone sees data they weren't supposed to see.
    *   *Analogy:* You wouldn't want a stranger reading your private diary.
    *   *How it's protected:* Passwords, Encryption.

2.  **Integrity (Keeping data accurate):** This is about maintaining the consistency and trustworthiness of data. Data should not be changed or deleted by unauthorized persons. A breach of integrity is when data is altered.
    *   *Analogy:* You wouldn't want someone to be able to change the amount on a check you wrote.
    *   *How it's protected:* File permissions, version control.

3.  **Availability (Keeping things running):** This means that information and systems must be available for use when authorized users need them. A breach of availability is when you can't access your data or a service.
    *   *Analogy:* You should be able to withdraw money from an ATM whenever you need to.
    *   *How it's protected:* Backups, hardware maintenance.

---

### **Part 2: Common Threats (How the CIA Triad is Attacked)**

Hackers use various tools and tricks to compromise the CIA triad. Here are the most common ones.

#### **Malware (Malicious Software)**
This is any software intentionally designed to cause damage to a computer or network.
*   **Viruses/Worms:** These are designed to spread from one computer to another, often causing damage or slowing systems down (attacking **Availability**).
*   **Ransomware:** This is a particularly nasty type of malware that encrypts all of your files, making them unusable. The attacker then demands a "ransom" payment to unlock them (a direct attack on **Availability**).
*   **Spyware/Keyloggers:** This malware hides on your computer and secretly records your activity, such as your keystrokes, to steal your passwords and credit card numbers (attacking **Confidentiality**).

#### **Social Engineering & Phishing**
Often, the easiest way for a hacker to get in isn't by breaking through a digital wall, but by tricking a person into opening the door.

*   **Social Engineering:** The art of manipulating people into giving up confidential information. It relies on exploiting human psychology—curiosity, fear, or a desire to be helpful.

*   **Phishing:** This is the most common form of social engineering.
    *   **What it is:** The attacker sends you a fraudulent email or text message that appears to be from a legitimate company (e.g., your bank, Netflix, or Amazon).
    *   **The Goal:** The message will try to create a sense of urgency, like "Your account has been compromised, click here to secure it NOW!" The link takes you to a **fake login page** that looks identical to the real one. When you enter your username and password, you are sending it directly to the attacker.

---

### **Part 3: Your Defenses (How to Protect Yourself)**

You don't need to be a cybersecurity expert to be safe. Following a few simple best practices can protect you from the vast majority of attacks.

#### **1. Use Strong Passwords (or Passphrases!)**
A "complex" password like `P@ssw0rd1!` is actually very weak. Computers are great at guessing short, complex passwords. A much better strategy is to use a **passphrase**.

*   **What it is:** A sequence of four or more random, unrelated words.
*   **Example:** `Correct-Horse-Battery-Staple`
*   **Why it's better:** This passphrase is over 20 characters long and would take a computer billions of years to guess. However, it's relatively easy for a human to remember. Use a different passphrase for every important account.

#### **2. Enable Multi-Factor Authentication (MFA) - The Single Most Important Thing You Can Do**
MFA (also called 2FA or Two-Factor Authentication) provides a second layer of security that protects you even if your password is stolen. It requires you to provide **two or more** types of proof of your identity:

1.  **Something you KNOW:** Your password.
2.  **Something you HAVE:** A one-time code sent to your phone via SMS or an authenticator app (like Google Authenticator or Authy).
3.  **Something you ARE:** Your fingerprint or face (biometrics).

**Why it works:** If a phisher steals your password, they still can't log in to your account because they don't have your phone to receive the MFA code. **You should enable MFA on every account that offers it (email, banking, social media, etc.).**

---

### **Day 8 Summary**

*   The goal of cybersecurity is to maintain **Confidentiality**, **Integrity**, and **Availability** (CIA).
*   Common threats include **Malware** (like ransomware) and **Social Engineering** (like phishing).
*   Your best defenses are using long, unique **passphrases** and enabling **Multi-Factor Authentication (MFA)** everywhere possible.

You've completed Day 8! Tomorrow, we'll explore two modern IT concepts: **Databases** and **Cloud Computing**.

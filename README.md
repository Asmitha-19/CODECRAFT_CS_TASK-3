Author: C ASMITHA

This Python project helps users test the strength and security of their passwords by analyzing multiple factors such as length, character diversity, patterns, entropy, and more.
It gives a clear score, strength level, and suggestions to improve the password.

⭐ Overview

This tool checks how secure a password is by detecting weaknesses like:

Too short passwords

Missing uppercase/lowercase letters

Missing numbers or special symbols

Repeated characters

Keyboard patterns (like qwerty, asdf, 1234)

Common passwords

Low entropy (mathematical strength)

It also calculates entropy in bits, which tells how difficult it is for attackers to brute-force the password.

📌 Features (Detailed)
✔ 1. Length Validation

Longer passwords are harder to crack.
The program rewards passwords with:

12+ characters (strong)

8–11 characters (good)

Less than 8 characters (weak)

✔ 2. Character Variety Check

The password is checked for the presence of:

🔠 Uppercase letters

🔡 Lowercase letters

🔢 Numbers

🔣 Special characters

More variety = stronger password.

✔ 3. Repeating Character Detection

Avoids patterns like:

aaa
111
%%%%


Repeated characters reduce security.

✔ 4. Common Password Detection

Weak passwords like:

password
123456
admin
qwerty
letmein


are flagged as dangerous.

✔ 5. Keyboard Pattern Detection

Identifies insecure patterns:

qwerty
asdf
zxcv
1234
abcd

✔ 6. Entropy Calculation

Computes entropy in bits, using:

entropy = length × log2(character_set_size)


Entropy levels:

50+ bits → High security

30–50 bits → Moderate

Below 30 bits → Weak

✔ 7. Final Score (0–100)

The strength score is generated based on all checks.

Strength Levels:

🔥 80–100 → VERY STRONG

💪 60–79 → STRONG

👍 40–59 → MEDIUM

⚠️ 0–39 → WEAK

✔ 8. Helpful Suggestions

After analysis, the program prints a list of suggestions such as:

Add uppercase letters

Add special characters

Increase length

Avoid repeated values

📂 Project Structure
Password-Strength-Checker/
│
├── password_checker.py
└── README.md

▶️ How to Run

Open a terminal and run:

python password_checker.py

📊 Example Output
=== PASSWORD ANALYSIS ===
Strength Score: 40/100
Entropy: 24.58 bits
Strength: MEDIUM

Suggestions:
 - Add at least one uppercase letter.
 - Add at least one number.
 - Password entropy is low. Increase complexity.

🧑‍💻 Author

C ASMITHA
Developed as part of a Python security project to analyze and enhance user password strength.

📄 License

This project is free to use for learning, research, and educational purposes.

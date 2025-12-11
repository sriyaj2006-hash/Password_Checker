Problem Statement: 
To check the strength of the password entered by the user.

1. Password Strength Evaluation Logic
   
The core function check_password_strength() evaluates the input password using five major 
criteria:

  Minimum length (8+ characters)

   Contains at least one uppercase letter

  Contains at least one lowercase letter

   Contains at least one digit

  Contains at least one special character


The function returns:

A strength score (0 to 5)

A list of feedback tips for missing criteria

2. Scoring Algorithm

Each password criterion is worth 1 point, giving a maximum possible score of 5.

The algorithm uses built-in Python string methods such as:

isupper()

islower()

isdigit()

Membership checks for symbols (e.g., in "!@#$%^&*()")

This ensures clean, readable, and efficient validation code.

3. Feedback System
   
If any criterion is not met, the system:

Identifies the missing requirement

Creates clear improvement suggestions

Returns them to the user (via console or GUI)

This helps users quickly improve weak passwords.


4. GUI Integration
   
A graphical interface is developed using Tkinter to enhance usability.

The GUI includes:

A password entry box

A button to evaluate password strength

Emoji-based strength indicators:

● WEAK
○ MEDIUM
◎STRONG

A text area showing detailed improvement suggestions

5. Benefits of the GUI

More interactive and visually appealing

No need for terminal commands

Clear visual strength indicators

Real-time, user-friendly feedback


6. User-Friendly Output
   
The GUI displays:

The password strength category (Weak / Medium / Strong)

The emoji-based visual indicator

Suggestions for improvement (if applicable)


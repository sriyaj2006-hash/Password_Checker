import tkinter as tk
from tkinter import messagebox
from tkinter import ttk

def check_password_strength(password):
    score = 0
    feedback = []
    
    if len(password) >= 8: score += 1
    else: feedback.append("• 8+ characters")
    
    if any(c.isupper() for c in password): score += 1
    else: feedback.append("• Uppercase letter")
    
    if any(c.islower() for c in password): score += 1
    else: feedback.append("• Lowercase letter")
    
    if any(c.isdigit() for c in password): score += 1
    else: feedback.append("• Numbers")
    
    special = "!@#$%^&*"
    if any(c in special for c in password): score += 1
    else: feedback.append("• Special char")
    
    if score == 5: return "🟢 STRONG", feedback
    elif score >= 3: return "🟡 MEDIUM", feedback
    else: return "🔴 WEAK", feedback

def check_password():
    password = entry.get()
    if not password:
        messagebox.showwarning("⚠", "Enter a password!")
        return
    
    strength, tips = check_password_strength(password)
    result_label.config(text=f"Strength: {strength}")
    
    tips_text = "\n".join(tips)
    messagebox.showinfo("💡 Tips", tips_text if tips else "Perfect password! 🎉")

def center_window(win, width=420, height=280):
    win.update_idletasks()
    screen_width = win.winfo_screenwidth()
    screen_height = win.winfo_screenheight()
    x = (screen_width // 2) - (width // 2)
    y = (screen_height // 2) - (height // 2)
    win.geometry(f"{width}x{height}+{x}+{y}")

# Create GUI window
root = tk.Tk()
root.title("🔐 Password Strength Checker")
root.configure(bg="#0f172a")  # dark slate background

# Center window
center_window(root, 420, 280)
root.resizable(False, False)

# Use ttk style for a more modern look
style = ttk.Style()
style.theme_use("clam")  # a cleaner built‑in theme[web:6][web:12]

# Button style
style.configure(
    "Accent.TButton",
    font=("Segoe UI", 11, "bold"),
    padding=8,
    foreground="white",
    background="#22c55e",
    borderwidth=0
)
style.map(
    "Accent.TButton",
    background=[("active", "#16a34a")],
)

# Labels style
style.configure(
    "Title.TLabel",
    font=("Segoe UI", 18, "bold"),
    foreground="white",
    background="#0f172a"
)
style.configure(
    "Body.TLabel",
    font=("Segoe UI", 11),
    foreground="#cbd5f5",
    background="#0f172a"
)

# Frame as card
card = tk.Frame(root, bg="#020617", bd=0, highlightthickness=0)
card.pack(expand=True, fill="both", padx=20, pady=20)

# Title
title_label = ttk.Label(
    card,
    text="🔐 Password Strength Checker",
    style="Title.TLabel",
    anchor="center"
)
title_label.pack(pady=(5, 10))

# Input label
input_label = ttk.Label(
    card,
    text="Enter password",
    style="Body.TLabel"
)
input_label.pack(pady=(5, 2))

# Input field
entry_var = tk.StringVar()
entry = ttk.Entry(
    card,
    textvariable=entry_var,
    font=("Segoe UI", 12),
    show="*",
    justify="center"
)
entry.pack(pady=5, ipady=4, fill="x", padx=10)

# Check button
check_btn = ttk.Button(
    card,
    text="✅ Check Strength",
    style="Accent.TButton",
    command=check_password
)
check_btn.pack(pady=12)

# Result label
result_label = ttk.Label(
    card,
    text="Strength: Enter password to check",
    style="Body.TLabel"
)
result_label.pack(pady=(5, 0))

# Small hint
hint_label = ttk.Label(
    card,
    text="Tip: Use a mix of letters, numbers, and symbols.",
    style="Body.TLabel",
    foreground="#64748b"
)
hint_label.pack(pady=(6, 0))

# Focus entry on start
entry.focus()

root.mainloop()

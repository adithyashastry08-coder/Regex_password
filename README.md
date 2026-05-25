# 🔐 Password Validator

A simple and elegant **Password Validator** web app built with [Streamlit](https://streamlit.io/) and Python's `re` (regex) module. It provides real-time feedback on whether a user's password meets modern security requirements.

---

## 🚀 Demo

Enter a password in the input field, click **Check Password**, and instantly find out if it's valid — along with detailed feedback if it isn't.

---

## 🎨 Features

- ✅ Validates passwords against a strict security policy
- 🎨 Custom gradient background (red → blue) via injected CSS
- 🔒 Password input is masked (`type="password"`)
- 💬 Clear, user-friendly error messages listing exactly what's missing
- ⚡ Lightweight — no database or backend required

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [Streamlit](https://streamlit.io/) | Web UI framework |
| `re` (Python stdlib) | Regex-based password validation |

---

## 📋 Password Requirements

The validator enforces the following rules:

| Rule | Requirement |
|------|------------|
| Length | Minimum **8 characters** |
| Uppercase | At least **one uppercase letter** (A–Z) |
| Lowercase | At least **one lowercase letter** (a–z) |
| Digit | At least **one number** (0–9) |
| Special Character | At least one of: `! @ # $ % ^ & *` |

---

## 🧠 Code Explanation

### 1. Imports

```python
import streamlit as st
import re
```

- `streamlit` — provides all UI components (title, text input, buttons, alerts).
- `re` — Python's built-in regular expressions library, used to define and match the password pattern.

---

### 2. Custom Background Styling

```python
st.markdown(
    """
    <style>
    .stApp {
        background: linear-gradient(to right, red, blue);
    }
    </style>
    """,
    unsafe_allow_html=True
)
```

Streamlit allows injecting raw HTML/CSS via `st.markdown()` with `unsafe_allow_html=True`. Here, a **CSS linear gradient** is applied to `.stApp` (the root Streamlit container), creating a red-to-blue background across the page.

---

### 3. Regex Password Pattern

```python
pattern = re.compile(
    r'(?=.*[A-Z])'        # At least one uppercase letter
    r'(?=.*[a-z])'        # At least one lowercase letter
    r'(?=.*\d)'           # At least one digit
    r'(?=.*[!@#$%^&*])'   # At least one special character
    r'[A-Za-z\d!@#$%^&*]{8,}'  # Minimum 8 characters
)
```

This compiles a single regex pattern made up of **lookaheads** and a **character class**:

| Component | Meaning |
|-----------|---------|
| `(?=.*[A-Z])` | Lookahead: ensures at least one uppercase letter exists anywhere in the string |
| `(?=.*[a-z])` | Lookahead: ensures at least one lowercase letter exists |
| `(?=.*\d)` | Lookahead: ensures at least one digit (0–9) exists |
| `(?=.*[!@#$%^&*])` | Lookahead: ensures at least one special character exists |
| `[A-Za-z\d!@#$%^&*]{8,}` | The full string must consist only of allowed characters and be **8+ characters long** |

> **Why lookaheads?** They check for a condition *without consuming characters*, letting you enforce multiple independent rules on the same string simultaneously.

`re.compile()` pre-compiles the pattern for efficiency.

---

### 4. Streamlit UI

```python
st.title("Password Validator")
password = st.text_input("Enter your password", type="password")
```

- `st.title()` — renders the app heading.
- `st.text_input(..., type="password")` — renders a masked input field so the password characters are hidden.

---

### 5. Validation Logic

```python
if st.button("Check Password"):
    if pattern.fullmatch(password):
        st.success("Password is valid.")
    else:
        st.error("Invalid password.")
        st.write("Your password must:")
        st.write("- Be at least 8 characters long")
        st.write("- Contain at least one uppercase letter")
        st.write("- Contain at least one lowercase letter")
        st.write("- Contain at least one digit")
        st.write("- Contain at least one special character (!@#$%^&*)")
```

- `st.button()` — triggers validation only when clicked.
- `pattern.fullmatch(password)` — checks that the **entire** string matches the pattern (not just a substring).
- `st.success()` — displays a green success banner.
- `st.error()` — displays a red error banner, followed by a checklist of all requirements.

---

## 📦 Installation & Running

### Prerequisites

- Python 3.7+
- pip

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/your-username/password-validator.git
cd password-validator

# 2. Install dependencies
pip install streamlit

# 3. Run the app
streamlit run app.py
```

The app will open automatically in your browser at `http://localhost:8501`.

---

## 📁 Project Structure

```
password-validator/
│
├── app.py          # Main Streamlit application
└── README.md       # Project documentation
```

---

## 📌 Example Passwords

| Password | Valid? | Reason |
|----------|--------|--------|
| `hello` | ❌ | Too short, no uppercase, digit, or special char |
| `Hello123` | ❌ | Missing special character |
| `Hello@12` | ✅ | Meets all requirements |
| `P@ssw0rd!` | ✅ | Meets all requirements |

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

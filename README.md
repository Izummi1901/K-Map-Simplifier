# K-Map Simplifier

A GUI-based Karnaugh Map (K-Map) simplification tool developed in Python using Tkinter. The application simplifies Boolean expressions for 2-variable, 3-variable, and 4-variable K-Maps using Sum of Products (SOP) minimization techniques.

The project provides an interactive visual interface where users can enter values directly into the K-Map grid, generate optimized Boolean expressions, and understand logic minimization through visual grouping and step-by-step explanations.

---

# Features

- Supports:
  - 2-variable K-Maps
  - 3-variable K-Maps
  - 4-variable K-Maps

- Interactive GUI using Tkinter
- Toggle cells between:
  - `0`
  - `1`
  - `X` (Don't Care)

- Automatic SOP minimization
- Gray code-based K-Map layout generation
- Wrap-around grouping support
- Visual highlighting of groups
- Displays minimized Boolean expressions
- Step-by-step grouping explanation panel
- Beginner-friendly digital logic learning tool

---

# Tech Stack

- Python
- Tkinter
- ttk (Themed Tkinter Widgets)

---

# How It Works

1. Select the number of variables (2, 3, or 4).
2. Click on K-Map cells to assign values.
3. Press **Minimize (SOP)**.
4. The application:
   - Finds valid groups
   - Applies Boolean minimization
   - Generates simplified SOP expression
   - Displays grouping steps visually

---

# Core Functionalities

- Gray code sequence generation
- Dynamic K-Map layout creation
- Greedy grouping algorithm
- SOP expression generation
- Visual K-Map rendering
- Group detection with wrap-around logic

---

# Installation

```bash
git clone https://github.com/your-username/K-Map-Simplifier.git
cd K-Map-Simplifier
```

# Run the Application

```bash
python app.py
```

---

# Project Structure

```bash
K-Map-Simplifier/
├── app.py
└── README.md
```

---

# Educational Purpose

This project is useful for students learning:

- Digital Electronics
- Boolean Algebra
- Logic Circuit Simplification
- Karnaugh Maps (K-Maps)

---

# Future Improvements

- POS (Product of Sums) simplification
- Quine–McCluskey algorithm integration
- Logic circuit diagram generation
- Dark mode interface
- More than 4-variable support
- Direct Boolean expression input

---


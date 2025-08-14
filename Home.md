# Language SelectionGUI Wiki

## Overview
**Language Suggestion** is a beginner-friendly Java application designed to help users select the right programming language for their project type. It provides starter templates with explanations, color-coded output, and a GUI to make learning easy and intuitive.

## Features
- **Project type suggestions:**
  - Web → JavaScript
  - Mobile → Java
  - Game → C#
  - Data Analysis → Python
- **In-depth starter templates:**
  - Core language concepts explained
  - Real-world examples
  - Quick cheat sheet notes for reference
- **Color-coded template output:**
  - Web → Steel Blue / Dark Gray text
  - Mobile → Yellow
  - Game → Red
  - Data → Green
- **GUI application:** Easy-to-use interface with buttons for each project type and optional “Copy to Clipboard” feature.

## Installation
### Requirements
- Java JDK installed
- Terminal on macOS, Linux, or Windows (for compilation)
- Optional: macOS `.command` script for double-click launching

### Steps
1. Clone the repository:
```bash
git clone https://github.com/Jamacbeth/Language_SelectionGUI.App.git
cd Language_SelectionGUI.App
Compile the Java program:

bash
Copy
Edit
javac LanguageSuggestionGUI.java
Run the program:

bash
Copy
Edit
java LanguageSuggestionGUI
(macOS only) Optional: run via .command file for double-click launching.

Templates
All templates are located in the templates/ folder:

Template	Description
JavaMobile.txt	Java mobile starter template
JavaScriptWeb.txt	JavaScript web starter template
CSharpGame.txt	C# game starter template
PythonData.txt	Python data analysis starter template

Template features:

Comments explaining syntax and key concepts

Practical examples

Quick cheat sheet notes for easy reference

How It Works
User selects a project type (web, mobile, game, data) in the GUI.

Program determines the suggested language.

Program loads the corresponding template from templates/.

Output includes color-coded text and starter template with explanations.

User can repeat the selection multiple times.

Optional: copy the template to the clipboard for quick use.

Demo Screenshots
Web

Mobile

Game

Data

Clipboard Feature

Future Enhancements
Interactive “write and check” exercises for beginners

Additional languages and frameworks

GUI improvements with better readability

Troubleshooting
Template not found: Ensure the templates/ folder is in the same directory as LanguageSuggestionGUI.java or .jar.

Program doesn’t run on double-click (macOS): Use the .command script or run via terminal.

Terminal output colors missing: Ensure your terminal supports ANSI color codes.

License
This project is licensed under the MIT License. See the LICENSE file for details.
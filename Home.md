# Welcome to the Language Selection GUI Wiki

## Demo

<div align="center">
  <img src="assets/demo.gif" alt="Demo of Language Selection GUI" width="600">
</div>

## Overview

**Language Suggestion GUI** is a beginner-friendly Java application designed to help users select the right programming language for their project type and provide starter templates with explanations. It's perfect for learning and quick project initialization.

## Features

- **Project type suggestions:**
  - Web → JavaScript
  - Mobile → Java
  - Game → C#
  - Data Analysis → Python

- **In-depth starter templates:**
  - Core language concepts explained
  - Real-world examples
  - Quick cheat notes for reference

- **Color-coded template output:**
  - Web → Dark Gray
  - Mobile → Yellow
  - Game → Red
  - Data → Green

- **Runs globally:**
  - GUI desktop launcher on macOS
  - Optional CLI via terminal

## Installation

### Requirements

- Java JDK installed
- Terminal on macOS, Linux, or Windows (for CLI)

### Steps

1. Clone the repo:
```bash
git clone https://github.com/Jamacbeth/Language_SelectionGUI.App.git
cd Language_SelectionGUI.App
Compile the Java program:

bash
Copy
Edit
javac LanguageSuggestionGUI.java
Run the GUI:

bash
Copy
Edit
java LanguageSuggestionGUI
(macOS) Optional: run via .command file for double-click launching.

Templates
All templates are located in the templates folder:

JavaMobile.txt – Java mobile starter template

JavaScriptWeb.txt – JavaScript web starter template

CSharpGame.txt – C# game starter template

PythonData.txt – Python data analysis starter template

Each template includes:

Comments explaining syntax and key concepts

Practical examples

Quick cheat sheet notes for easy reference

How It Works
User selects a project type (web, mobile, game, data).

Program determines the suggested language.

Program loads the corresponding template from templates/ folder.

Output includes color-coded text and starter template with explanations.

User can repeat the selection multiple times.

Future Enhancements
Interactive “write and check” exercises for beginners

Additional languages and frameworks

GUI improvements with better readability

Troubleshooting
Template not found: Ensure the templates/ folder is in the same directory as LanguageSuggestion.jar.

Program doesn’t run on double-click (macOS): Use the .command script or run via terminal.

Terminal output colors missing: Ensure your terminal supports ANSI color codes.

License
This project is licensed under the MIT License. See the LICENSE file for details.
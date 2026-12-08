# ⚖️ Flask BMI Calculator

A web application built with **Python** and **Flask** that calculates Body Mass Index (BMI) from user-submitted weight and height inputs and returns the corresponding health classification.

## 📋 Overview

This project demonstrates server-side form handling, HTTP request routing (`GET` and `POST`), input normalization (comma-to-dot decimal conversion), and dynamic template rendering using Flask and Jinja2.

### Classification Rules

| BMI Range ($\text{kg/m}^2$) | Classification |
| :--- | :--- |
| `< 18.5` | Underweight (*Abaixo do peso*) |
| `18.5 – 24.9` | Normal weight (*Peso ideal*) |
| `25.0 – 29.9` | Overweight (*Acima do peso*) |
| `30.0 – 34.9` | Obesity Class I (*Obesidade*) |
| `35.0 – 39.9` | Obesity Class II (*Obesidade nível II*) |
| `≥ 40.0` | Obesity Class III (*Obesidade mórbida*) |

## 📂 Project Structure

```text
flask-bmi-calculator/
├── templates/
│   └── index.html       # Frontend form and result rendering (Jinja2)
├── app.py               # Flask routes and BMI calculation logic
└── requirements.txt     # Project dependencies

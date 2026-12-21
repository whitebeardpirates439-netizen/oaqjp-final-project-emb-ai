# Repository for final project

# Emotion Detection Web Application

## Project Overview

The Emotion Detection Web Application is a Python-based web application developed using the Flask framework. It analyzes text input and identifies the emotions expressed in the text using an Emotion Detection API.

The application processes user-provided text and detects five different emotions: anger, disgust, fear, joy, and sadness. It also identifies the dominant emotion based on the analysis results.

## Project Objectives

- Build a web application using Python and Flask.
- Integrate an Emotion Detection API.
- Analyze text and identify different emotions.
- Display emotion scores and the dominant emotion.
- Implement error handling for invalid or empty input.
- Perform static code analysis using PyLint.

## Technologies Used

- **Python** – Main programming language.
- **Flask** – Web application framework.
- **HTML** – Web page structure.
- **JavaScript** – Frontend functionality.
- **Emotion Detection API** – Text emotion analysis.
- **PyLint** – Python code quality and static analysis.

## Project Structure

```text
final_project/
│
├── server.py
├── templates/
│   └── index.html
│
├── static/
│   └── mywebscript.js
│
└── README.md
```

## Main Features

1. **Text Input:** Users can enter text for emotion analysis.
2. **Emotion Detection:** Analyzes text and identifies five emotions:
   - Anger
   - Disgust
   - Fear
   - Joy
   - Sadness
3. **Dominant Emotion:** Identifies the strongest emotion in the submitted text.
4. **Error Handling:** Handles invalid or empty text input.
5. **Web Interface:** Provides a simple interface using HTML, JavaScript, and Flask.

## Error Handling

The application includes error handling for invalid input.

- If the API returns HTTP status code 400, emotion values and dominant emotion are returned as `None`.
- If the user submits empty text, the application displays:

  `Invalid text! Please try again!`

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd final_project
```

### 3. Install Flask

```bash
pip install flask
```

### 4. Run the Application

```bash
python3 server.py
```

### 5. Open in Your Browser

```text
http://localhost:5000
```

## Code Quality and Testing

PyLint is used to perform static code analysis on `server.py`.

Run the following command:

```bash
pylint server.py
```

The project aims to achieve a PyLint score of **10/10** by following Python coding standards, adding appropriate docstrings, and improving code quality.

## Learning Outcomes

Through this project, I gained practical experience in:

- Developing web applications with Flask.
- Integrating external APIs with Python.
- Processing and analyzing text data.
- Handling HTTP responses and errors.
- Connecting frontend and backend components.
- Applying Python coding standards.
- Performing static code analysis using PyLint.

## Author

Developed as part of the IBM Skills Network learning program.



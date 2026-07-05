# Flatmates_Bill_Sharing_CLI_App

A simple yet powerful CLI application to generate a PDF bill for rent splitting between two flatmates. Perfect for keeping track of expenses and ensuring fair distribution.

[![Python](https://img.shields.io/badge/python-3.x-blue.svg)] [![License](https://img.shields.io/badge/license-MIT-green.svg)] [![Package Manager](https://img.shields.io/badge/package-manager-pip-yellow.svg)]

## Introduction

Flatmates_Bill_Sharing_CLI_App is a command-line interface (CLI) tool designed to simplify the process of splitting rent bills between two flatmates. It calculates each person's share based on their contributions and generates a detailed PDF report, making it easy to keep track of expenses and ensure fairness.

This project aims to provide a straightforward solution for managing shared living costs without the need for complex software or manual calculations.

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Technology Stack](#technology-stack)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [License](#license)

## Features

### Rent Calculation
- **What it does:** Calculates the individual share of rent based on contributions.
- **Why it exists:** Ensures that each flatmate pays their fair share without manual calculations.

### PDF Report Generation
- **What it does:** Generates a detailed PDF report summarizing the rent split.
- **Why it exists:** Provides a visual and easy-to-understand summary of expenses, making it simple to review and discuss with roommates.

## How It Works

Flatmates_Bill_Sharing_CLI_App follows a straightforward workflow:

1. The user inputs their contributions for the month.
2. The application calculates each flatmate's share based on these contributions.
3. A PDF report is generated, detailing the rent split and individual payments.

Below is an ASCII diagram illustrating the application flow:

```
User Input -> Calculation -> Report Generation -> Output
```

## Technology Stack

| Technology | Purpose |
|------------|---------|
| Python     | The primary programming language for developing the CLI app. |
| PDFKit     | A library used to generate PDF reports from HTML content. |

## Requirements

To run Flatmates_Bill_Sharing_CLI_App, you need:

- Python 3.x
- pip (Python package installer)

## Installation

You can install Flatmates_Bill_Sharing_CLI_App using pip:

```bash
pip install git+https://github.com/PartORG/Flatmates_Bill_Sharing_CLI_App.git
```

Alternatively, you can clone the repository and run it locally:

```bash
git clone https://github.com/PartORG/Flatmates_Bill_Sharing_CLI_App.git
cd Flatmates_Bill_Sharing_CLI_App
python main.py
```

## Configuration

No configuration is required for this CLI application. Simply run `main.py` to start the process.

## Quick Start

To generate a rent bill, follow these steps:

1. Open your terminal or command prompt.
2. Navigate to the project directory.
3. Run the following command:

```bash
python main.py --rent 1500 --flatmate1 800 --flatmate2 700
```

This will generate a PDF report summarizing the rent split.

## Usage

To use Flatmates_Bill_Sharing_CLI_App, simply run `main.py` with the necessary arguments:

```bash
python main.py --rent <total_rent> --flatmate1 <amount_flatmate1> --flatmate2 <amount_flatmate2>
```

For more information on available options, you can use the `--help` flag:

```bash
python main.py --help
```

## Project Structure

Below is a tree representation of the project structure:

```
Flatmates_Bill_Sharing_CLI_App/
├── .gitignore
├── README.md
├── __pycache__
│   ├── flat.cpython-311.pyc
│   └── report.cpython-311.pyc
├── files/
│   ├── design.txt
│   ├── house.png
│   └── report_1.pdf
├── flat.py
├── main.py
└── report.py
```

- `__pycache__/`: Contains compiled Python files.
- `files/`: Stores additional resources like design documents and images.
- `flat.py`: Handles the calculation of rent splits.
- `main.py`: The entry point for running the application.
- `report.py`: Manages PDF report generation.

## Development

The development workflow involves:

1. Writing code in Python.
2. Testing changes locally.
3. Generating documentation as needed.

## License

Flatmates_Bill_Sharing_CLI_App is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.
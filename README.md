# Flatmates_Bill_Sharing_CLI_App

A simple and efficient CLI application to generate a PDF bill for rent splitting between two flatmates. This tool ensures that both roommates know exactly how much they owe each other, making budgeting and financial management a breeze.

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

## Features
### Rent Splitting
- Automatically calculates the amount each flatmate needs to pay based on their share of the rent.
- Ensures accurate and fair distribution of expenses.

### PDF Generation
- Generates a professional-looking PDF bill that can be easily shared or printed.
- Supports customization through configuration files.

## How It Works
The application follows these steps:
1. **Input**: The user inputs the total rent amount and their respective shares.
2. **Calculation**: The app calculates how much each flatmate needs to pay.
3. **Output**: A PDF bill is generated, detailing the payment split.

## Technology Stack

| Technology | Purpose |
|------------|---------|
| Python     | Main programming language for script execution. |
| ReportLab  | Library used for generating PDF documents. |

ReportLab is a powerful library that allows for the creation of complex and visually appealing PDFs, making it ideal for this application.

## Requirements
- Python 3.x (version not specified in repository)

## Installation
To install the Flatmates Bill Sharing CLI App, follow these steps:

1. Clone the repository:
   ```bash
   git clone https://github.com/PartORG/Flatmates_Bill_Sharing_CLI_App.git
   ```

2. Navigate to the project directory:
   ```bash
   cd Flatmates_Bill_Sharing_CLI_App
   ```

3. Install dependencies (if any):
   ```bash
   pip install -r requirements.txt  # Assuming a requirements.txt file exists
   ```

## Configuration
The application does not require explicit configuration files or environment variables at this time.

## Quick Start
To use the Flatmates Bill Sharing CLI App, run the following command:

```bash
python main.py --total-rent 1200 --share-1 50 --share-2 50
```

This will generate a PDF bill for rent splitting between two flatmates with equal shares.

## Usage
To see all available options and usage instructions, run:

```bash
python main.py --help
```

## Project Structure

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

- `main.py`: The entry point of the application.
- `flat.py` and `report.py`: Supporting Python scripts for rent calculation and PDF generation, respectively.

## Development

The development workflow involves:
1. Writing new features in `flat.py`.
2. Updating the logic in `report.py` to generate accurate PDFs.
3. Testing changes locally using the provided entry points.

## Limitations
- Currently supports only two flatmates.
- No support for additional customization beyond basic rent splitting.

## License

This project is currently not licensed, so use it at your own risk.
# PAN Card Validation System

## Overview
A Streamlit application for validating Indian PAN cards against government regulations. The system performs format validation, data cleaning, and generates detailed reports.

## Features
- **File Upload**: Accepts CSV and Excel files
- **Format Validation**: Checks PAN against regex pattern `[5 uppercase letters][4 digits][1 uppercase letter]`
- **Data Cleaning**: Handles duplicates, case standardization, and whitespace
- **Business Rule Checks**: Detects adjacent repetitions and sequential patterns
- **Detailed Reporting**: Generates validation status reports
- **User-Friendly Interface**: Tabbed results display with download options

## Tech Stack
- **Frontend**: Streamlit
- **Backend**: Python
- **Data Processing**: Pandas
- **Version Control**: Git

## Installation

### Prerequisites
- Python 3.8+

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/aravindacv/IND_PAN_Validation.git
   cd pan-validation-system
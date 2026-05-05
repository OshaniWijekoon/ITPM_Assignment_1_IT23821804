## Author

Student Name: <Wijekoon M K G O K>
Registration Number: <IT23821804>
# ITPM_Assignment_1_IT23821804
ITPM_Assignment1

# Transliteration Accuracy Testing using Playwright

## Overview

This project evaluates the accuracy of a Sinhala transliteration system that converts chat-style Singlish input into Sinhala output. The testing is focused on identifying scenarios where the system produces incorrect or incomplete transliterations.

The system under test:
https://www.pixelssuite.com/chat-translator

## Objective

The objective of this project is to identify and automate test cases where the transliteration output does not match the expected Sinhala text. The evaluation is limited to the chat-style transliteration feature.

## Test Coverage

The test cases are designed based on 24 Singlish input categories, including:

* Question forms
* Commands
* Greetings
* Requests and responses
* Repeated words
* Punctuation usage
* Romanization variations
* English word insertions
* Platform names and abbreviations
* Numbers, dates, time formats
* Currency and measurements
* Slang expressions
* Online identifiers and emojis

A total of 50 negative test cases are included, each representing a failure in transliteration accuracy.

## Tools and Technologies

* Python
* Playwright
* Pandas
* OpenPyXL

## Installation

1. Install Python (version 3.8 or higher)

2. Install required packages:
   pip install pandas openpyxl playwright

3. Install Playwright browsers:
   playwright install

## How to Run

Navigate to the project directory:

cd <project_folder_path>

Run the automation script:

python test_automation.py --excel "<path_to_excel_file>"

Example:

python test_automation.py --excel "Assignment_1_Test_Cases.xlsx"

## Expected Behavior

* The script reads input data from the Excel file
* Each Singlish input is submitted to the web application
* The Sinhala output is captured
* The result is compared with the expected output
* The Excel file is updated with actual output and status

## Notes

* Only the chat-style transliteration feature is tested
* Performance, security, and backend testing are not included
* All test cases are designed to identify incorrect transliteration behavior


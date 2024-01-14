# Project Overview

Over the past 6 months, in my free time, I've been creating this application to collaboratively create NYT Sunday-style crossword puzzles. I've created crossword puzzles for family members in the past using a combination of pen and paper, Excel, and Word. I wanted to create a tool with a modern simple interface to streamline the process.

## Workflow

Before undertaking any engineering work for this project, I established a workflow for the application based on my existing process:

### 1. Load/Create View

<img width="1424" alt="load_create" src="https://github.com/karina-peters/crossword-designer/assets/91792739/b751c34c-6788-44a6-925c-4c164d55664c">

### 2. Puzzle Edit

<img width="1423" alt="puzzle_edit" src="https://github.com/karina-peters/crossword-designer/assets/91792739/9354c27c-46bd-4fbe-be56-ef7d24292c36">

### 3. Answer Draft View

<img width="1439" alt="answer_draft" src="https://github.com/karina-peters/crossword-designer/assets/91792739/b0908cc3-208b-4b16-a367-c22f5b8f31f7">

### 4. Clue Edit View

<img width="1423" alt="clue_edit" src="https://github.com/karina-peters/crossword-designer/assets/91792739/f602ff46-5d78-4839-ac1c-02257e3e1f30">

### 5. Summary View

<img width="1425" alt="summary" src="https://github.com/karina-peters/crossword-designer/assets/91792739/0c1a31d1-6c38-482b-8610-1d5d8dfa6349">

### 6. Metrics View

<img width="1440" alt="metrics" src="https://github.com/karina-peters/crossword-designer/assets/91792739/100915ed-3a62-4ffc-9b1b-e9d7057d3445">

## Features

* Firebase integration to support sign-in and puzzle save
* New puzzle creation with custom title and dimensions
* Access to public puzzles created by other users
* Lock option to prevent puzzle editing
* Automatic puzzle numbering and re-numbering
* Puzzle edit modes for answers, overlays (circles, shades), and black squares (spacers)
* Puzzle view modes for highlighting across and/or down answers for the selected square
* Easy square selection with mouse or arrow keys
* Puzzle metrics to assess compliance with crossword standards (connectedness, symmetry, duplicate words, white square frequency, word length)

## Project Management

* GitHub Project Board to manage bugs and features
* GitHub CI Pipeline to automatically run build and test scripts on each pull request
* Comprehensive unit test suite with 95% code coverage

## Challenges

This is my most complex personal project and I've put a lot of thought into application architecture. It was a challenge to decide what frameworks to use, how functionality should be broken up into components and services, and how components should call each other to avoid circular dependencies.

## Outstanding Work

* Web Hosting
* Imporved UI Design:
* User Testing
# Event Registration System

## Project description
The Event Registration System is a simple Python mini-application. It allows a user to add, view, search, update, and delete event participant registrations.

## Features
- Add a participant with an ID, name, email, and event.
- View all registered participants.
- Search for a participant by ID.
- Update participant details.
- Delete a registration.
- View the total number of registrations.

## How to run the program
1. Install Python 3.
2. Install Jupyter Notebook.
3. Open Jupyter Notebook.
4. Open the file notebooks_a (1).ipynb.
5. Run the code cells to use and test the project.

   ```bash
   python main.py
   ```

## Data structures used
- **Lists:** `event_list` stores event names and `participant_ids` stores participant IDs.
- **Dictionary:** `participants` stores each participant's name, email, and selected event.
- **Set:** `registered_emails` prevents the same email from being registered twice.
- **Tuple:** `get_registration_summary()` returns the system status and participant count together.
- **Strings:** `strip()`, `title()`, `lower()`, and `join()` clean and display text.

## Code quality
The program uses meaningful variable and function names, indentation, comments, and docstrings. The code is organized into functions.

## Git and GitHub
After testing the program, initialize a Git repository, make meaningful commits, create a feature branch, merge it into the main branch, and push the project to GitHub. Add your actual GitHub repository link and screenshots of your own commits and branch history to the reflection report.

## Team management
Add the real names of group members and explain the tasks completed by each member.
Project documentation updated.
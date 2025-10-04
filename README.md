# Task Tackler - Streamlit App

A beautiful task management and productivity app built with Streamlit that replicates the functionality of your HTML file.

## Features

- **Dashboard**: Overview of upcoming deadlines, study history, and weekly study hours
- **AI Smart Calendar**: Interactive calendar with navigation
- **Focus Timer**: Pomodoro-style timer for focused work sessions
- **Motivation Zone**: Daily quotes and progress statistics

## Installation

1. Install the required dependencies:
```bash
pip install -r requirements.txt
```

## Running the App

To run the Streamlit app, use the following command:

```bash
streamlit run app.py
```

The app will open in your default web browser at `http://localhost:8501`

## Features Overview

### Dashboard
- Displays upcoming deadlines with priority badges
- Shows study history in a table format
- Weekly study hours visualization
- Mini calendar view

### AI Smart Calendar
- Full calendar view with month navigation
- Today's schedule display
- Interactive date selection

### Focus Timer
- 25-minute Pomodoro timer
- Start, pause, and reset controls
- Visual countdown display

### Motivation Zone
- Random daily motivational quotes
- Streak tracking
- Progress statistics cards

## Customization

The app uses the same styling and layout as your original HTML file, including:
- Gradient backgrounds
- Card-based layout
- Modern UI components
- Responsive design
- Custom color scheme

All the data is currently hardcoded as sample data, but you can easily modify the `app.py` file to connect to a database or external data source.

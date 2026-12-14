
# ⚡ Pulse – Personalized Energy & Productivity Assistant

🏆 **2nd Place – Health Track | Rutgers Code for Impact 2026**

## Overview

Pulse is an interactive Streamlit application that helps students make personalized nutrition and productivity decisions based on their sleep, stress levels, available time, and personal goals.

The application uses a rule-based energy scoring algorithm and conditional filtering to generate food recommendations and actionable productivity strategies.

## Key Features

- Personalized energy score on a 0–100 scale
- Energy classification into high, moderate, and low states
- Food recommendations based on preparation time and user goals
- Estimated food costs and preparation times
- Personalized productivity and recovery strategies
- Emergency Mode for immediate action recommendations
- Interactive interface with sliders, dropdowns, progress bars, and custom recommendation cards
- Rutgers College Avenue campus context

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application logic and recommendation system |
| Streamlit | Interactive web application |
| HTML/CSS | Custom recommendation cards and styling |
| Python Random Module | Randomized selection of eligible food options |
| Git/GitHub | Version control and collaboration |

## Technical Implementation

### 1. Energy Scoring Algorithm

The application calculates a user's energy score using a rule-based formula:

Energy Score = max(0, min(100, Sleep × 10 − Stress × 5))

The score is constrained between 0 and 100 and classified into three categories:

| Energy Score | Classification |
|---|---|
| 60–100 | High Energy |
| 30–59 | Moderate Energy |
| 0–29 | Low Energy |

These classifications determine the productivity strategies displayed to the user.

### 2. Food Recommendation System

Food options are stored as a list of Python dictionaries containing:

- Food name
- Preparation time
- Estimated price
- Energy category

The recommendation system uses Python list comprehensions and conditional logic to filter food options based on the user's available time and selected goal.

For example:

- Stay awake: Quick or balanced energy options
- Stay full: High or balanced energy options

If fewer than two eligible options remain, the application falls back to the original food list. Python's random sampling functionality selects recommendations from the resulting options without duplication.

### 3. Personalized Productivity Strategies

The application generates different productivity recommendations based on the user's calculated energy state.

| Energy State | Recommended Strategy |
|---|---|
| High | Begin studying and take periodic breaks |
| Moderate | Have a snack and study in shorter blocks |
| Low | Eat, reset, and begin light studying |
| Emergency Mode | Prioritize immediate action |

### 4. Interactive User Interface

Streamlit provides an accessible interface for collecting user inputs and displaying recommendations. Custom HTML and CSS are used to style food recommendation cards, while progress bars visualize the calculated energy score.

## Application Preview

The following example demonstrates how Pulse translates
user inputs into an energy score, food recommendations,
and personalized productivity strategies.

![Pulse Application Demo](pulse-demo.png)

## Running Locally

Install Streamlit:

```bash
pip install streamlit
```

Run the application:

```bash
streamlit run app.py
```

## Limitations

- The energy score is heuristic-based rather than clinically validated.
- Food recommendations use a predefined dataset.
- Recommendations are randomized rather than ranked through an optimization algorithm.
- Campus availability information is static rather than connected to a live API.
- The application does not currently store historical user data.

## Future Improvements

- Integrate real-time campus dining information
- Expand the food database and nutritional information
- Incorporate budget and dietary preference filters
- Develop a weighted recommendation ranking system
- Track historical energy patterns
- Validate scoring and recommendation effectiveness through user feedback

## Recognition

Pulse earned 2nd place in the Health Track at Rutgers Code for Impact 2026. Thank you to my partner Alveena Aftab and judge 

## Project Demo

[View the original hackathon submission and demonstration on Devpost](https://devpost.com/software/pulse-lctdir)



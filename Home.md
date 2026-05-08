# Environmental Monitoring Dashboard
> COMP2850 Group Project - University of Leeds - COIL Group 1

A mobile application that displays live crop sensor data to help farmers and agricultural workers detect pest and disease risks early, and monitor environmental conditions in the field. Built as part of an international COIL collaboration with the University of Fort Hare, South Africa.

## Table of Contents
- [Project Overview](#project-overview)
- [Tech Stack](#tech-stack)
- [Running the App Locally](#running-the-app-locally)
- [Documentation](#documentation)
- [Repository Structure](#repository-structure)
- [Team](#team)


## Project Overview

The dashboard ingests sensor data from three crop sites: **Maize, Brassica, Orchard** , delivered via LoRaWAN as CSV files. The app processes and visualises six environmental metrics per site:
| Metric | Unit |
|-|-|
| Temperature | °C |
| Humidity | % |
| Leaf Wetness | |
| Light | lux |
| Vibration | |
| Pest Count | |

Each reading is classified as `normal`, `warning`, or `critical` based on predefined alert thresholds. The dashboard surfaces these alerts in real time so users can act quickly.

The system is built on a three-layer architecture:
- **Data layer** - SQLite database populated from CSV sensor feeds
- **Logic layer** - Python/pandas processing and alert evaluation
- **Presentation layer** - Kivy/KivyMD mobile UI

## Tech Stack
 
| Layer | Technology |
|-|-|
| Language | Python 3.9+ |
| UI Framework | Kivy, KivyMD |
| Database | SQLite |
| Data Processing | pandas |
| Sensor Protocol | LoRaWAN (CSV input) |
| Version Control | Git / GitHub |

## Running the App Locally

### Prerequisites
```
pip install kivy
pip install bcrypt
pip install opencv-python
pip install kivymd
pip install python-dateutil
pip install tensorflow
pip install pytest
```

> [!NOTE]
> GitHub Codespaces is not supported, Kivy requires a display. Run locally using a virtual environment.

## Documentation
 
All documentation lives in the `/Documentation` folder of the repository.
 
| File | Description |
|-|-|
| [`requirements.md`](https://github.com/2850-Group/2850_Environmental_Project/blob/main/Documentation/requirements.md) | Functional and non-functional requirements |
| [`stakeholder-map.md`](https://github.com/2850-Group/2850_Environmental_Project/blob/main/Documentation/Stakeholders/stakeholder-map.md) | Key stakeholders, influence levels, and user needs |
| [`Personas Folder`](https://github.com/2850-Group/2850_Environmental_Project/tree/main/Documentation/Stakeholders/Personas) | User personas for the four main user groups |
| [`User Stories Folder`](https://github.com/2850-Group/2850_Environmental_Project/tree/main/Documentation/Stakeholders/User%20Stories) | User stories across all stakeholder groups |

## Repository Structure
```
2850_Environmental_Project/
├── Code
│   ├── Database
│   │   ├── Queries
│   │   │   ├── __init__.py
│   │   │   ├── calculate_average_for_x_days.py
│   │   │   ├── get_row_based_on_date.py
│   │   │   ├── pest_control.db
│   │   │   ├── query_tests.py
│   │   │   ├── sign_in.py
│   │   │   └── unit_tests.py
│   │   ├── __init__.py
│   │   ├── csv_visualiser.py
│   │   ├── database_test.py
│   │   ├── initialise_database.py
│   │   ├── pest_control.db
│   │   └── pest_monitoring.csv
│   ├── bridge.py
│   ├── model.py
│   └── test_bridge.py
├── Dashboard.py
├── Dashboard_test.py
├── Documentation
│   ├── Database Diagrams
│   │   ├── query-list.md
│   │   └── version-1.png
│   ├── Meeting Minutes
│   │   ├── 04-03-2026.md
│   │   ├── 06-04-2026.md
│   │   ├── 18-02-2026.md
│   │   ├── 18-03-2026.md
│   │   ├── 22-03-2026.md
│   │   ├── 29-04-2026.md
│   │   └── template.md
│   ├── Sprint Goals
│   │   └── sprints.md
│   ├── Stakeholders
│   │   ├── Personas
│   │   │   ├── persona_1_john.md
│   │   │   ├── persona_2_stephanie.md
│   │   │   ├── persona_3_emma.md
│   │   │   ├── persona_4_drcharles.md
│   │   │   ├── persona_5_ben.md
│   │   │   ├── persona_6_penelope.md
│   │   │   └── template_persona.md
│   │   ├── User Stories
│   │   │   ├── template_user_stories.md
│   │   │   ├── user_story_ben.md
│   │   │   ├── user_story_drcharles.md
│   │   │   ├── user_story_emma.md
│   │   │   ├── user_story_john.md
│   │   │   ├── user_story_penelope.md
│   │   │   └── user_story_stephanie.md
│   │   └── stakeholder-map.md
│   ├── Subroutine Documentation
│   │   └── Statistics.md
│   ├── Testing
│   │   └── tests-to-do.md
│   ├── definition-of-done.md
│   └── requirements.md
├── README.md
├── __init__.py
├── captured_crops
│   ├── crop_20260506_103536.png
│   ├── crop_20260507_154640.png
│   ├── crop_20260507_154905.png
│   ├── crop_20260507_154952.png
│   ├── crop_20260507_155036.png
│   ├── crop_20260508_102934.png
│   ├── crop_20260508_103149.png
│   ├── crop_20260508_103434.png
│   ├── crop_20260508_103835.png
│   ├── crop_20260508_104633.png
│   ├── crop_20260508_104650.png
│   └── crop_20260508_104847.png
├── class_names.txt
└── crop_disease_model.keras
```

## Team
 
| Name | Role(s) |
|-|-|
| Sara Alnajjar | Stakeholder Representative, UI Designer |
| Ashwin Smith | UI Designer, Product Owner |
| Holly Duncan | Project Manager, UI Designer |
| Liam Hallinan | Data Analyst, UI Designer |
| Isobel Martin | Data Analyst, Product Owner |
| **Dr Julian Brookes** | Academic Product Owner |
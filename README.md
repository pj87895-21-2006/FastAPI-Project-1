#Patient Management System API

A RESTful Patient Management API built using FastAPI and Pydantic to manage patient records, validate patient information, and calculate Body Mass Index (BMI) with automatic health-category classification.

Project Overview

The Patient Management System provides API endpoints to create, retrieve, update, and delete patient records.

It uses FastAPI for building REST APIs, Pydantic for data validation, and JSON files for storing patient data.

Features

- Create new patient records
- Retrieve all patient records
- Retrieve individual patient details
- Update existing patient information
- Delete patient records
- Automatic BMI calculation
- BMI-based health category classification
- Input validation using Pydantic
- HTTP error handling for invalid requests and missing patients
- Interactive API documentation

Tech Stack

- Python
- FastAPI
- Pydantic
- JSON
- Uvicorn

Project Structure

Patient-Management-API/
│
├── main.py
├── patients.json
├── requirements.txt
└── README.md

Through this project, I practiced:

- Building RESTful APIs using FastAPI
- Creating Pydantic models for data validation
- Implementing CRUD operations
- Handling HTTP exceptions and status codes
- Working with JSON files for data persistence
- Using computed fields for derived data
- Understanding API request and response structures

Disclaimer

This project is intended for educational purposes only. It is not designed for storing real patient medical records or making clinical decisions.


Developed as a learning project to strengthen backend development and REST API fundamentals.


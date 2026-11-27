UNHCR Refugee Information Collector
Project Overview
The UNHCR Refugee Information Collector is a Python-based application developed as a capstone project for the Python Module.

The application retrieves refugee statistics from publicly available UNHCR data sources and collects refugee situation information from UNHCR webpages. The collected information is stored in databases and presented through a simple user interface.

This project demonstrates practical application of Python programming concepts including API integration, web scraping, database management, file handling, and object-oriented programming.

Problem Statement
Refugee statistics and situation updates are valuable resources for students, researchers, humanitarian practitioners, and policymakers. However, accessing and organizing this information often requires manually navigating multiple sources.

This project addresses that challenge by automating the retrieval, storage, and display of refugee information from publicly available UNHCR sources.

Project Objectives
General Objective
Develop a Python application that collects, stores, and displays refugee information from publicly available UNHCR data sources.

Specific Objectives
Retrieve refugee statistics from a UNHCR public API.
Store refugee statistics in an SQLite database.
Scrape refugee situation information from a UNHCR webpage.
Store scraped webpage information in a MongoDB database.
Provide a simple interface for viewing stored information.
Key Features
Refugee Statistics Retrieval
Connects to a UNHCR public API.
Retrieves refugee statistics for selected countries.
SQLite Database Storage
Stores structured refugee statistics.
Supports retrieval and querying of stored data.
Web Scraping
Extracts refugee situation information from selected UNHCR webpages.
Parses webpage content using BeautifulSoup.
MongoDB Storage
Stores scraped data as MongoDB documents.
Preserves titles, dates, and summaries.
User Interface
Built with Streamlit.
Displays collected refugee information in an accessible format.
Data Sources
UNHCR Refugee Statistics API
Format: JSON
Purpose: Retrieval of structured refugee statistics
UNHCR Refugee Situation Pages
Format: HTML
Purpose: Extraction of refugee situation updates through web scraping
Data Collected
The application collects:

Country name
Year
Refugee population figures
Situation update title
Publication date
Summary or introductory text
Technology Stack
Technology	Purpose
Python	Core application development
Streamlit	User interface
Requests	API communication
BeautifulSoup	Web scraping
SQLite	Relational database storage
MongoDB	Document database storage
JSON	Processing API responses
Git & GitHub	Version control
Project Scope
Included
UNHCR API integration
Web scraping from a UNHCR webpage
SQLite database storage
MongoDB document storage
Streamlit interface
Basic error handling and input validation
Excluded
Advanced data analytics
Machine learning
User authentication
Real-time synchronization
Integration with external humanitarian systems
Python Concepts Demonstrated
Variables and data types
Conditional statements and loops
Lists, dictionaries, tuples, and sets
Functions
Object-Oriented Programming
File handling
Exception handling
Input validation
SQLite database operations
MongoDB document operations
API integration
Web scraping
Expected Deliverables
The completed application will enable users to:

Retrieve refugee statistics from a UNHCR API.
Store and retrieve refugee statistics using SQLite.
Scrape refugee situation information from UNHCR webpages.
Store and retrieve scraped information using MongoDB.
View refugee information through a Streamlit interface.

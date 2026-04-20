# Project-Exploring-eBay-Car-Sales-Data
This project focuses on the cleaning and exploratory analysis of a scraped dataset containing 50,000 used car listings from eBay Kleinanzeigen, the classifieds section of the German eBay website. Using Python and the Pandas library, the analysis uncovers market trends, brand popularity, and the relationship between vehicle price and mileage.

🚗 Exploring eBay Car Sales Data
Data Cleaning and Market Analysis of Used Car Listings in Germany.

📋 Project Overview
The goal of this project is to take a messy, raw dataset of used car sales and transform it into a clean format for analysis. The project covers the entire data science workflow, from identifying incomplete data and correcting types to performing high-level brand aggregation.

🛠️ Tools & Technologies
Language: Python 3.x

Libraries: * Pandas (Data cleaning and aggregation)

NumPy (Vectorized operations)

Environment: Jupyter Notebook

🎯 The Analytical Challenges
1. Data Cleaning & Normalization
The raw dataset contained non-standard column names (camelCase instead of snake_case) and numerical data stored as text (e.g., prices with "$" and mileage with "km").

Solution: Cleaned and renamed columns for better readability and converted string-based numerical columns to int and float types for mathematical processing.

2. Identifying "Noise" and Outliers
The dataset included listings with impossible prices ($0 or $99 million) and registration years that were logically incorrect (e.g., the year 1000 or 9999).

Solution: Filtered the data to focus on realistic price ranges ($1 to $350,000) and registration years between 1900 and 2016.

3. Brand-Level Aggregation
With hundreds of unique car models, it was difficult to see which brands provided the best value.

Solution: Aggregated data for the top 20 most popular brands to calculate mean prices and mean mileage.

🏗️ Key Findings
Brand Popularity & Pricing
Market Dominance: German manufacturers (Volkswagen, BMW, Opel, Mercedes Benz, Audi) dominate the listings, accounting for over 50% of the total dataset.

The Luxury Gap: There is a distinct price gap between luxury brands (Audi, BMW, Mercedes) and more budget-friendly options (Ford, Opel).

Price vs. Mileage Relationship
The analysis explored whether higher mileage significantly impacts the resale value of top brands.

Observation: Across the top 6 brands, mean mileage remained relatively consistent (within 10% of each other), but prices varied wildly. This suggests that for premium brands, brand prestige often outweighs high mileage in determining resale value.

🏗️ Project Workflow
Initial Inspection: Using .info() and .head() to identify missing values and formatting issues.

Column Refactoring: Converting column names to snake_case for Pythonic consistency.

Data Type Conversion: Stripping non-numeric characters from "price" and "odometer" columns.

Distribution Analysis: Analyzing date columns and registration years to identify invalid data points.

Aggregation: Using dictionary mapping and series construction to compare brand performance.

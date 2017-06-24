Welcome to the Summer2017ADSProject-1 wiki!

This Project involves webScrapping of the Weather Data from NOAA for the California State and to analyze the hourly station data on a daily basis.

The below-mentioned steps give the insight into the steps involved in the analysis of the California Station Weather data:
* The First step involves web scrapping of the data from the NOAA Website via the link provided to the JSON file which the system ingestion.py reads and creates one file/day in the Amazon Bucket.
* The ingestion.py reads the data in the link for which the data is requested and compares with the latest consolidated data with the latest date and creates a file without any data duplicates.
* The Second step is performing Exploratory data analysis on the 
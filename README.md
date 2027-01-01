Store Scraper

A Python and Selenium tool that finds online stores that are paused or closed when they should be open, then emails a colour-coded Excel report.

Features
Detects paused stores that only accept preorders during their posted hours
Flags stores that show as closed during their posted hours
Spots stores with no menu and ratings below 3.5
Groups stores by US timezone using ZIP codes
Skips duplicate stores
Runs on a schedule and emails the report after each run
Tech Stack

Python · Selenium · pandas · openpyxl

Setup

You need Python 3 and Google Chrome.

Install the dependencies:
bash
pip install selenium pandas openpyxl pytz zipcodes
Add input.xlsx to the project folder with these exact column names:
Column	Description
website_url	Store page URL
zipcode	Store ZIP code
interval	Time between runs (whole number)
unit	minutes or hours
runs	Number of runs
email	Address that receives the report

Add one store per row. Fill in interval, unit, runs and email in the first row only.

Run the scraper:
bash
python main.py
Report Colours
Colour	Status	Meaning
Violet	Paused	Only taking preorders during posted hours
Gold	Flagged	Shows as closed during posted hours
Blue	No Menu	Nothing available to order
Red	Closed	Outside posted hours, as expected
White	Open	No action needed
Orange (rating cell)	Low Rating	Rating below 3.5

Each row also includes the store's local time, address, phone, hours, rating, review count, tags and page link.

Author
Dhruvi Shah

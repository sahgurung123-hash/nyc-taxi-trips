# New York taxi trips: when are cabs busiest?

A small practice project in Python. I took a sample of 6,433 New York taxi trips and looked at which hours are busiest on weekdays and weekends.

![Average taxi trips per hour on weekdays and weekends](trips_by_hour.svg)

## What I found

- Weekday cabs are busiest from 6 pm to 7 pm.
- Weekends have no single peak. They stay busy from about 10 am to 8 pm.
- Just after midnight, weekends get about twice as many trips as weekdays.

## How I did it

1. Checked the data for duplicates, missing values and odd dates.
2. Removed one trip from 28 February, because the rest is all March 2019.
3. Counted trips by hour and divided by the number of days. March had 21 weekdays but only 10 weekend days, so plain totals would be misleading.

It is one month of sample data, so it shows the daily pattern and not the real number of taxis in the city.

## Run it

Open `taxi_trips.ipynb` in Google Colab or Jupyter and run all the cells. The data loads from a link, so there is nothing to download.

## Data and tools

- Data: [taxis.csv from seaborn-data](https://github.com/mwaskom/seaborn-data), taken from the [NYC Taxi and Limousine Commission trip records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
- Tools: Python, pandas, matplotlib. I used Claude to help with the code.

Sahil Gurung, BCA Data Science student at UPES Dehradun

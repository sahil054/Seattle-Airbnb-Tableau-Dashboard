# Seattle Airbnb Pricing Dashboard (Tableau)

An interactive Tableau dashboard analyzing 2016 Seattle Airbnb data to show what drives nightly pricing and where hosts earn the most.

https://public.tableau.com/app/profile/sahil.joshi8537/viz/Seattle_Airbnb_Project_17962505700200/Dashboard1

`dashboard.png`: <img width="1512" height="807" alt="image" src="https://github.com/user-attachments/assets/a2eedf14-0ff8-48f5-bf2a-dd715e87da1e" />

## Business Question
A prospective host wants to list a property on Airbnb. Which location, bedroom count, and time of year give the best chance of success?

## Dataset
Airbnb Listings 2016 (Seattle), sourced from Kaggle. The dataset and project walkthrough come from Alex the Analyst's Tableau tutorial. The analysis, dashboard build, and findings below are my own write-up.

## Dashboard Contents
- **Price by Zipcode:** average nightly price across 27 Seattle zip codes
- **Price per Zipcode (map):** the same prices mapped geographically
- **Price per Bedroom:** average price by bedroom count
- **Distinct Count: Bedrooms:** number of listings at each bedroom count
- **Revenue for Year:** weekly revenue trend across 2016

## Key Findings
- **Location matters:** average price ranged from about $65 in zip code 98125 to about $207 in 98134, roughly a 3x spread across the city.
- **Price scales with size:** average price rose from about $96 for 1 bedroom to about $585 for 6 bedrooms.
- **Supply is concentrated in small units:** of 2,580 listings in the bedroom view, 1,811 are 1-bedroom, while only 5 have 6 bedrooms, so large units are scarce.
- **Revenue grew through 2016:** weekly revenue climbed from roughly $1M in January to over $2M by year end, with a plateau through the second half.

## Tools
Tableau Desktop (Public Edition), Mapbox, Excel/CSV source data

## Files
- `Seattle_Airbnb_Project.twb`: Tableau workbook

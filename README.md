# Chicago Rideshare

Where do rideshare trips start in Chicago, and how does that relate to the income and racial makeup of each neighbourhood?

The notebook maps about 42 million rideshare pickups (October 2020 to October 2021) across Chicago's 77 community areas and compares them with median household income and the share of white residents.

![Rideshare pickups and median household income](Output/INCOME_Pickup.png)

## What it found

Pickups concentrate in the Near North Side, Near West Side, Lake View, the Loop and West Town. In a regression of pickup density on income and white share, neither predictor is statistically significant and together they explain about 6% of the variation, so on this evidence the two explain little of where pickups happen. The two predictors are also strongly correlated with each other (0.86).

## Files

| Path | Contents |
| --- | --- |
| `Assignment 3.ipynb` | The analysis |
| `Data/CA_Boundaries/` | Community area boundaries (City of Chicago) |
| `Data/Median_Income.csv` | Median household income and non-white share by community area (CMAP Community Data Snapshots, July 2021) |
| `Data/pickups_by_community_area.csv` | Pickups per community area |
| `Data/pickups_by_pickup_point.csv` | Pickups per reported pickup point, for the heatmap |
| `Output/` | Static maps (PNG) and interactive maps (HTML) |

The two pickup tables hold the counts from the original November 2021 run, taken from the maps saved at the time. With them in place the notebook runs without downloading anything, except the rides-per-month chart, which asks the Chicago Data Portal for monthly totals and saves them to `Data/pickups_by_month.csv`.

## Data sources

- [Transportation Network Providers - Trips](https://data.cityofchicago.org/Transportation/Transportation-Network-Providers-Trips/m6dm-c72p), City of Chicago Data Portal
- [Boundaries - Community Areas](https://data.cityofchicago.org/Facilities-Geographic-Boundaries/Boundaries-Community-Areas-current-/cauq-8yn6), City of Chicago Data Portal
- [Community Data Snapshots](https://datahub.cmap.illinois.gov/dataset/community-data-snapshots-raw-data), CMAP Data Hub

## Run it

```
pip install -r requirements.txt
jupyter notebook "Assignment 3.ipynb"
```

It also runs in Google Colab: the first cell clones this repository if the `Data` folder is not found.

No API keys are needed. To refresh the pickup counts from the data portal, delete the `pickups_by_*.csv` files and run the notebook again. A free Socrata app token in the `SOCRATA_APP_TOKEN` environment variable is optional and raises the portal's rate limit.

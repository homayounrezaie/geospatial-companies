# Geo Companies

A curated CSV dataset of geospatial, GIS, remote sensing, drone, LiDAR, and satellite-data-related companies.

The repository currently contains one main dataset:

- [geo-companies.csv](/Users/a.rezaie/claude/geo-companies/geo-companies.csv)

As of April 17, 2026, the CSV contains `6,573` data rows.

## What This Is

This repository is intended as a starting point for:

- market research
- competitive landscape analysis
- lead generation
- partnership scouting
- ecosystem mapping

The dataset is geospatial-focused, but it is not a perfect ground-truth registry. Some rows are richly populated, while others are sparse and still need manual verification.

## File Format

- Encoding: `UTF-8`
- Delimiter: comma
- Header row: yes

## Schema

`geo-companies.csv` contains these columns:

- `name`
- `website`
- `country`
- `city`
- `industry_category`
- `short_description`
- `products_services`
- `uses_gis`
- `uses_remote_sensing`
- `uses_drones`
- `uses_lidar`
- `uses_satellite_data`
- `source_links`
- `linkedin_url`
- `followers`
- `estimated_revenue`

## Column Notes

- `name`: company or organization name
- `website`: primary website when available
- `country`, `city`: basic location fields
- `industry_category`: rough classification such as GIS partner, remote sensing, surveying, drone ecosystem, and related buckets
- `short_description`: short summary of the company or product focus
- `products_services`: product, service, or capability notes
- `uses_gis`, `uses_remote_sensing`, `uses_drones`, `uses_lidar`, `uses_satellite_data`: simple `yes`/blank capability flags
- `source_links`: source URLs used for the row
- `linkedin_url`, `followers`: optional LinkedIn signal fields
- `estimated_revenue`: optional commercial signal field

## Caveats

- Missing values are expected.
- Some rows are stronger than others in source quality.
- Company names and websites may change over time.
- A few rows may represent organizations, programs, research groups, or products closely tied to the geospatial ecosystem rather than pure private companies.
- This dataset should be reviewed before high-stakes commercial use.

## Suggested Market Research Fields

If you want to extend this dataset for deeper market research, add fields like:

- founded year
- headquarters
- target customer type
- product category
- pricing model
- deployment model
- industry verticals
- notable customers
- competitors
- funding
- employee count
- recent news

## Usage

Example with Python:

```python
import csv

with open("geo-companies.csv", newline="", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))

print(len(rows))
print(rows[0]["name"], rows[0]["website"])
```

## Contributing

Useful improvements include:

- filling missing websites
- adding better source links
- correcting company names
- expanding product and market fields
- removing duplicates
- validating questionable rows

When updating rows, prefer adding a source URL so the data stays auditable.

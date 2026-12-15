# **Understanding Wildfire Data**

*A primer for the wildfire area-level enhancement data sets: Where CAL FIRE data come from, how its data files work, how to link them to further information, and what the known caveats are.*

# 1. Purpose of this document

This is a working reference for anyone pulling or reviewing area-level wildfire data. It's meant to sit alongside the variable summary workbook and answer the "why this table, why this caveat" questions before they come up individually. It's not a replacement for the CAL FIRE documentation linked in Section 5.

“Calfire.R” contains code for cleaning the raw data files.

# 2. CAL FIRE Wildfire Perimeter Data

CAL FIRE collects and maintains a digitized database of wildfire perimeters. The data are collected from several agencies (Bureau of Land Management, California State Parks, National Park Service, United States Forest Service, United States Fish and Wildlife) and are updated each spring annually (CAL FIRE 2026).

The collection criteria for wildfires appearing in the data have changed over time.

| **Time Period** | **Criteria**                                                                                                                                                                                                        |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Pre-1991        | ≥ 10 acres                                                                                                                                                                                                          |
| 1991-2002       | ≥10 acres timber, ≥30 acres brush, ≥300 acres grass, damages or destroys three residence or one commercial structure or does \$300,000 worth of damage, or results in loss of life.                                 |
| 2002-2008       | ≥10 acres timber, ≥50 acres brush, ≥300 acres grass, damages or destroys three or more residential or commercial structures (doesn’t include outbuildings, sheds, chicken coops, etc.), or results in loss of life. |
| 2008-present    | ≥10 acres timber, ≥50 acres brush, ≥300 acres grass, damages or destroys three or more structures or does \$300,000 worth of damage, or results in loss of life.                                                    |

# 4. Caveats

Each annual update includes not only new wildfires, but also corrections to previously published wildfires. Therefore, it is possible that the current data will change slightly in future years.

From the [Wildfire Perimeters](https://www.fire.ca.gov/what-we-do/fire-resource-assessment-program/fire-perimeters) page: “Fires are undoubtedly missing or contain missing or incorrect attribute data. Some fires are missing because historical records were lost or damaged, were too small for the minimum cutoffs, had inadequate documentation or have not yet been incorporated into the database.”

# 5. Documentation 

CALFIRE: [Historical Fire Perimeter Data Dictionary](https://34c031f8-c9fd-4018-8c5a-4159cdff6b0d-cdn-endpoint.azureedge.net/-/media/calfire-website/what-we-do/fire-resource-assessment-program---frap/data-dictionary-updated-april-2025.pdf?rev=99e4dccd9d654a6f9ed9556c0b7e3445&hash=371C2A47D6A96261C91E0008A1BABC20), [Historical Fire Perimeters](https://www.fire.ca.gov/what-we-do/fire-resource-assessment-program/fire-perimeters)

**References**

CAL FIRE. 2026. “Historical Fire Perimeters.” https://www.fire.ca.gov/what-we-do/fire-resource-assessment-program/fire-perimeters.

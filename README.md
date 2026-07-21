# DATA132 – Project Final
## Spatial Network Modeling and Infrastructure Resilience using NASA Black Marble

### Team Members
- Monika V (2024UG000338)
- Abhishek Kharvi (2024UG000246)

### Course
DATA132 – Data Visualization and Storytelling (DVST)

### Project Overview
This project analyzes the resilience of Karnataka's district network using NASA Black Marble nighttime light (NTL) data. Nighttime light intensity is used as a proxy for economic activity. Administrative districts are represented as nodes in a spatial network, and resilience is evaluated through topological and socioeconomic attack simulations.

### Repository Contents
- `DVST_Project4_BlackMarble_Network.ipynb` – Complete reproducible workflow.
- `DVST_Project4_Report.pdf` – Analytical project report.

### Requirements
- Python
- blackmarblepy
- geopandas
- networkx
- rasterstats
- scipy
- matplotlib
- numpy

### Reproducibility
1. Install the required Python libraries.
2. Configure a valid NASA Earthdata Bearer Token.
3. Run the notebook from the first cell to the last.

4. choose the file (gadm41_IND_2.json.zip)from the folder
5. The notebook downloads NASA Black Marble data, computes zonal statistics, constructs the spatial network, performs centrality analysis, and executes resilience simulations.

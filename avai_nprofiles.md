## 📄 [0_count_avai_nprofiles.py](https://github.com/CarolinaAmadio/bitsea_complement/wiki/CLIMATOLOGIES/0_count_avai_nprofiles.py)

This script performs the following tasks:

1. **Counts** the number of available BGC-Argo float profiles per basin, using the **full dataset** (climatological months).
2. **Plots** the distribution of available profiles across climatological months (January to December).

It uses the function `timerequestors.Clim_month()` to assign all BGC-Argo profiles to a specific climatological month, enabling aggregation **independent of the specific year**.

This is useful for assessing **temporal coverage** of the dataset before computing climatologies.

### Example Plots

<p align="center">
    <img src="https://github.com/user-attachments/assets/0d9dc6a6-d79d-4c59-9fdc-00d3c7539364" width="40%" />
</p>
*Figure 1: Monthly distribution of profiles for the selected basin (saved locally as csv).*

<p align="center">
    <img src="https://github.com/user-attachments/assets/b82b8cb9-d51f-418e-841c-382ea28519a2" width="40%" />
</p>
*Figure 2: Profiles distribution across different basins (saved locally as png).*

[← Back to Main Sections](https://github.com/CarolinaAmadio/bitsea_complement/wiki/CLIMATOLOGIES)
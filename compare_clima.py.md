## 📄 [compare_climatologies.py](https://github.com/CarolinaAmadio/bitsea_complement/wiki/compare_climatologies.py)

This script compares vertical climatologies from BGC-Argo floats and in situ datasets for each Mediterranean sub-basin (excluding the Atlantic).

1. Input: BGC-Argo Float Profiles: Yearly averaged mean and standard deviation NetCDF files for  from BGC-Argo floats. Insitu 
   Climatology: The climatology data for the O2o variable from in situ, computed for each sub-basin.

2. Method: Profile Comparison: For each sub-basin, the script compares the vertical profiles of oxygen from both BGC-Argo floats 
   and in situ climatology. Data Interpolation: Profiles are interpolated onto model depth levels for standardization.
   Visualization: Vertical profiles are plotted for each sub-basin, showing both float and in situ data along with their vertical 
   standard deviations.

3. Output:
   PNG Figures: Vertical profile plots for each sub-basin, showing the comparison between BGC-Argo and in situ data. These plots 
   are saved as PNG files.
   NetCDF Files: The script does not modify or create new NetCDF files but uses pre-existing files to generate the comparison.

### Example Plots

<p align="center">
    <img src="https://github.com/user-attachments/assets/0aeeeca0-6526-4ccc-8a20-20ece7ad3fc8" width="40%" />
</p>




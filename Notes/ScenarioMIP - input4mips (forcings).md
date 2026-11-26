tags: [[ClimateSet]]

# Forcings

Forcings dataset summary: https://docs.google.com/document/d/1pU9IiJvPJwRvIgVaSDdJ4O0Jeorv_2ekEtted34K9cA/edit?tab=t.0

anthro forcings include: land use, GHG, chemically reactive gasses, aerosols  @oneillScenarioModelIntercomparison2016

mole fraction in air: 
- average or representative concentration value within that specific grid cell
- number of moles of a specific gas (e.g., CO2) divided by the total number of moles of all gases in a given volume of air
- generally **not accumulated** for the whole grid in the sense of a sum. Rather, it's a measure of intensity or density within that specific part of the atmosphere

GHG (greenhouse gases)
- CO2
- CH4

aerosol
- Black carbon (CH4)

**Sulfur Dioxide (SO2)**: Sulfur Dioxide (SO2) is a **gas** but is primarily known as an **air pollutant** and a precursor to **sulfate aerosols** (cooling effect)
- **SO2F2 (Sulfuryl Fluoride)**, which is a different chemical (a potent greenhouse gas) from SO2


# regridding

enlarge (repeat values across lat)

## types of vars


- **Intensive**: quantity whose value doesn't change with the grid cell size (temperature, velocities, concentrations, pressure)
- **Extensive**: quantity whose value changes with the grid cell size (mass)


## types of interpolation

https://earthsystemmodeling.org/regrid/#:~:text=Some%20destination%20points%20may%20not,the%20corresponding%20destination%20cell%20area.

- **Bilinear**: Linear interpolation in 2 or 3 dimensions.
- **First-order conservative**: Preserves the integral of the source field across the regridding.
	- For this method, weight calculation is based on the ratio of source cell area overlapped with the corresponding destination cell area.
	- total quantity or sum of the field's values remains the same after a regridding process
		- If you had 100 liters of water distributed on your original grid, after regridding to a new grid, you still have 100 liters of water, just potentially distributed differently among the new grid cell

regrid to conserve total quanity: [MAP_A2A](https://wiki.seas.harvard.edu/geos-chem/index.php/Regridding_in_GEOS-Chem) - area-preserving mapping scheme
- The MAP_A2A algorithm is set up to regrid extensive quantities. So in order for us to use it to regrid winds, we must first multiply the winds by the pressure on the input grid in order to create an extensive uantity (e.g. a "mass flux"). Then we must divide by the pressure on the output grid to convert back to a wind.
## which interp for concentrations?

from gemini:
For concentrations like "mole fraction of carbon dioxide in the air," **bilinear interpolation** (`remapbil` in CDO) is often used because concentration is a smoothly varying field. However, if the analysis requires strict conservation of the total _mass_ of CO2 in a region, then converting concentration to mass (e.g., mass per unit area) and using a **conservative** method (`remapcon` in CDO) for that mass field would be more appropriate.
Learn more about these and other remapping techniques: [The Perils of Regridding: Examples Using a Global Precipitation Dataset in - AMS Journals](https://journals.ametsoc.org/view/journals/apme/60/11/JAMC-D-20-0259.1.xml)
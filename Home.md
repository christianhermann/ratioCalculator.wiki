![Ratio Calculator](https://github.com/christianhermann/ratioCalculator/assets/89738195/7f9bf18a-7464-4c76-b8bc-187a121d7bcb)

## Installation
Just run app.r in rStudio. Install the needed packages if asked.

## Workflow

1. Import a current time curve through one of the import buttons.
    *  The data needs to be comma seperated and have the following columns (Sweep, Time, InwardCurrent, OutwardCurrent, ...). The names can be variable.
2. Calculate offset corrected current density values. Once calculation is done, a plot will be created in the plot tab.
3. Use the input fields on the bottom left to create "pharmaceuticals application lines". The start and end numbers are refering to the sweep, not the time. The height is refering to the current density. 
4. Adjust plot parameters
5. Save the plot
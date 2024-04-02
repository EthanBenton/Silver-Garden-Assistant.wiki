# Data Processing and Visualization
**Authors:** Jonah Peterson, Joshua Miller
## Overview

This component of the project is involved in processing the simulated data from the JSON file produced in Data Simulation. The data is then displayed as a graph and is also generated to sorted data that is sent to an html file.

## Generating a Graph from JSON Output

- Note: this process may be simplified in the future.
- When generating a graph utilizing a JSON file:
1. Place the input file within the same directory as graphing_tool.py.
- This directory is "Silver-Garden-Assistant/data_processing_visualization/src".
- This file should end in a .json format and contain at least three rows of valid data.
- Any output from Data Simulation or Data Processing steps is valid.
2. Utilizing the command line interface, input "python graphing_tool.py"
3. When asked, input the name or path to the .json file to be graphed.
4. When asked, input the graph title.
- This will be used for the file name.
5. Your completed graph will be displayed on-screen, as well as saved in the same directory as a .json file based on your inputted graph title.

## Generating processed data from JSON file

- Note: this process may be simplified in the future as it is still a work in progress.
1. Place the input JSON file inside of the same directory as htmlData.py.
2. Run htmlData.py by simply clicking the run button.
3. The file will execute and produce a file named "datasort.html".
4. Right click the file and click on "Reveal in File Explorer".
5. After finding the file in File Explorer, right click the file and click "Open", the processed data will be displayed in your web browser.
![processedData](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/113564123/f1fe31d8-1fbf-4484-b575-414f37c181cb)
- The output should look like this.
## Additional Notes:

[Link back to the Table of Contents](https://github.com/EthanBenton/Silver-Garden-Assistant/wiki/Table-of-Contents)

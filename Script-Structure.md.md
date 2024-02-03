## Script Structure
The script is structured as follows:

1. Importing Libraries: The necessary libraries, including os, urllib.request, and json, are imported.
2. Fetching User's Own IP: The script starts by fetching information about the user's own IP address using the ip-api.com service.
3. Clearing the Screen: If the TERM environment variable is set, the script clears the screen.
4. Displaying Colorful Header: A colorful header is displayed to enhance the user interface.
5. User Input Loop: The script enters a loop, continuously prompting the user for a target IP address.
6. Fetching IP Information: For each input, the script uses two different APIs (IP Stack and ip-api.com) to fetch information about the specified IP.
7. Displaying Information: If the information retrieval is successful, the script formats and displays various details such as IP type, continent, country, region, city, etc.
8. Google Maps Integration: The script provides an option for users to find the exact location on Google Maps using latitude and longitude coordinates.
9. Error Handling: If the information retrieval is not successful, an error message is displayed, and the user is prompted to try again.

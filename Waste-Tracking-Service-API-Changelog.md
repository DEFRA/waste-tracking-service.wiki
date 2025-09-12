# Waste Tracking Service API Changelog
Use this Changelog to learn about API specification schema and documentation changes.

## 15 September 2025
### Features

- Line 97:<p>
  **receiver** and **receipt** made mandatory in **receiveMovementRequest**<p>
  ![alt text](https://github.com/DEFRA/waste-tracking-service/blob/DWT-492-Post-Publication-Review/docs/Line97_image.png)
- Line 97 and 102:<p>
  **organisationId** is changed to **organisationApiId**
- Line 144:<p>
  **otherReferencesForMovement** now contains new object with properties **label** and **reference**.<p>
  ![alt text](https://github.com/DEFRA/waste-tracking-service/blob/DWT-492-Post-Publication-Review/docs/Line144_image.png)
- Line: 183:<p>
  **description** expanded to include links to official EWC web site catalog.
- Line 245:<p>
  **description** improved for clarity i.e. better links to information. <p>
- Line 284:<p>
  **description** improved for clarity on the description of why the value is boolean.
- Line 286:<p>
  **description** expanded to include links to official Hazard codes web site.
- Line 329:<p> 
  **description** improved description of registrationNumber to include clearer listing of codes for Home Nations. 
- Line 405:<p>
  ditto as 329
- Line 446:<p>
  ditto as 329
- Line 477:<p>
  **description** expanded to include links to official D&R codes web site.
- Line 562:<p>
  Removed regular expression example
# Receipt of Waste API Changelog 
Use this Changelog to learn about API specification schema and documentation changes.
## 26 September 2025
### Features

- Line 89:<p>
  description updated to include **receiver** and **receipt** as mandatory parameters
- Line 237:<p>
  **typeOfContainers** nullable changed from true to false.
- Line 269:<p>
  description improved.
- Line 289:<p>
  description updated with new option for POPs name "Carrier did not provide detail".
- Line 353:<p>
  carrier object removed requirement mandatory for "meansOfTransport"
- Line 505:<p>
  **regulatoryPositionStatement** description further clarified with new links to home nation government sites. 
  ![alt text](https://github.com/DEFRA/waste-tracking-service/blob/DWT-492_sept15_review/changelog/Line505_image.png)
- Line 592, 600, 606 and 610:<p>
  **postCode** changed to **postcode**



## 15 September 2025
### Features

- Line 97:<p>
  **receiver** and **receipt** made mandatory in **receiveMovementRequest**<p>
  ![alt text](https://github.com/DEFRA/waste-tracking-service/blob/DWT-492-Post-Publication-Review/changelog/Line97_image.png)
- Line 90, 97 and 102:<p>2
  **organisationId** is changed to **organisationApiId**
- Line 144:<p>
  **otherReferencesForMovement** now contains new object with properties **label** and **reference**.<p>
  ![alt text](https://github.com/DEFRA/waste-tracking-service/blob/DWT-492-Post-Publication-Review/changelog/Line144_image.png)
- Line 183:<p>
  **description** expanded to include links to official EWC web site catalog.
- Line 245:<p>
  **description** improved for clarity i.e. better links to information on POPs. <p>
- Line 260:<p>
  **description** improved information on name of the Waste type.
- Line 284:<p>
  **description** improved for clarity on the description of why the POPs value is boolean.
- Line 290:<p>
  **description** expanded to include links to official Hazard codes web site.
- Line 329:<p> 
  **description** improved description of registrationNumber for carrier and BrokeOrDealer to include clearer listing of codes for Home Nations. 
  ![alt text](https://github.com/DEFRA/waste-tracking-service/blob/DWT-492-Post-Publication-Review/changelog/Line.png)
- Line 405:<p>
  ditto as 329
- Line 467:<p>
  **description** improved description of authorisationNumber for receiver to include clearer listing of codes for Home Nations.
  ![alt text](https://github.com/DEFRA/waste-tracking-service/blob/DWT-492-Post-Publication-Review/changelog//Line446_image.png)
- Line 477:<p>
  **description** expanded to include links to official D&R codes web site.
- Line 562:<p>
  Removed regular expression example
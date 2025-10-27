# Receipt of Waste API Changelog 
Use this Changelog to learn about API specification schema and documentation changes.
## 31 October 2025
### Features

- Line 07:<p>
  description changed to include new GET methods 
- Line 37:<p>
  schema change to include example as part of properties
- Line 74:<p>
  waste tracking id section removed
- Line 87:<p>
  new GET methods introduced
- Line 190:<p>
  new description for hazardousWasteConsignmentCode
- Line 228, 235 242:<p>
  organisationApiId changed globally to API Code
- Line 257:<p>
  hazardousWasteConsignmentCode description updated
- Line 283:<p>
  reasonForNoConsignmentCode description updated
- Line 362:<p>
  updated EWC description with improved links
- Line 286:<p> 
  moved containsPops and containsHazardous to wasteItems object
- Line 294:<p>
  updated description to EWC codes and updated links
- Line 352:<p>
  corrected business rule
- Line 356:<p>
  moved containsPops to wasteItems object
- Line 370:<p>
  removed containsPops to wasteItems object 
- Line 397:<p>
  updated POPs description with Code for each pop.
-   
  
  
 



## 26 September 2025
### Features

- Line 89:<p>
  description updated to include **receiver** and **receipt** as mandatory parameters.
- Line 234:<p>
  example updated.
- Line 237:<p>
  **typeOfContainers** nullable changed from true to false.
- Line 270:<p>
  **containsPops** description improved.
- Line 280:<p>
  Change to schema **WasteItem** new field for **pops** is **sourceOfComponents** Uses an enum to list the options of permitted sources.
- Line 283:<p>
  new description for new field **sourceOfComponents**
  Business rule changed.
- Line 298:<p>
  new **required** field for **components** **name**.
- Line 304:<p>
  Change to **pops** description from "Details not provided by carrier" to "Carrier did not provide detail".
  Business rule changed. 
- Line 308:<p>
  **concentration** description business rule changed. 
- Line 312:<p>
  New **description** section for **pops** with new business rules.
- Line 358:<p>
  Change to **example** as HP prefix is now permitted.
- Line 384:<p>
  carrier **required** list adds "meansOfTransport".
- Line 515:<p>
  **authorisationNumbers** has a new description and table of business rules.
- Line 558:<p>
  **regulatoryPositionStatement** description further clarified with new links to home nation government sites. 
  ![alt text](https://github.com/DEFRA/waste-tracking-service/blob/main/changelog/Line505_image.png)
- Line 626, 640, 606 and 614:<p>
  **postCode** changed to **postcode**
- Line 670:<p>
  Improved key examples in **Responses** object.



## 15 September 2025
### Features

- Line 97:<p>
  **receiver** and **receipt** made mandatory in **receiveMovementRequest**<p>
  ![alt text](https://github.com/DEFRA/waste-tracking-service/blob/main/changelog/Line97_image.png)
- Line 90, 97 and 102:<p>2
  **organisationId** is changed to **organisationApiId**
- Line 144:<p>
  **otherReferencesForMovement** now contains new object with properties **label** and **reference**.<p>
  ![alt text](https://github.com/DEFRA/waste-tracking-service/blob/main/changelog/Line144_image.png)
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
  ![alt text](https://github.com/DEFRA/waste-tracking-service/blob/main/changelog/Line.png)
- Line 405:<p>
  ditto as 329
- Line 467:<p>
  **description** improved description of authorisationNumber for receiver to include clearer listing of codes for Home Nations.
  ![alt text](https://github.com/DEFRA/waste-tracking-service/blob/main/changelog/Line446_image.png)
- Line 477:<p>
  **description** expanded to include links to official D&R codes web site.
- Line 562:<p>
  Removed regular expression example
# Receipt of Waste API Changelog 
Use this Changelog to learn about API specification schema and documentation changes.
## 07 November 2025
### Features

- Line 07:<p>
  description changed to include new GET methods
  [![alt text](https://github.com/DEFRA/waste-tracking-service/blob/main/changelog/api-new-gets.png)](https://github.com/DEFRA/waste-tracking-service/blob/main/changelog/api-new-gets.png)
  [![receivers only](initial-scope-receivers-only.png)](initial-scope-receivers-only.png)
- Line 37:<p>
  schema change to include example as part of properties
- Line 72:<p>
  waste tracking id section and example removed
- Line 85:<p>
  new GET methods introduced
  ![alt text](https://github.com/DEFRA/waste-tracking-service/blob/main/changelog/api-new-gets.png)
- Line 269:<p>
  new response description for GET pop names
- Line 278/285/292:<p>
  **receiveMovementRequest** description changed **organisationApiId** to **apiCode**
- Line 307:<p>
  new description for **hazardousWasteConsignmentCode**
- Line 257:<p>
  **hazardousWasteConsignmentCode** description updated
- Line 333:<p>
  **reasonForNoConsignmentCode** description updated
- Line 403/404:<p> 
  moved **containsPops** and **containsHazardous** to **wasteItems object**
- Line 411:<p>
  updated EWC description with improved links
- Line 440:<p>
  updated **numberOfContainers** description
- Line 448:<p>
  updated **typeOfContainers** description
- Line 469:<p>
  corrected business rule for **typeOfContainers** 
- Line 472:<p>
  moved **containsPops** to **wasteItems** object
- Line 475:<p>
  updated description for **containsPops**
- Line 483:<p>
  moved Pops to **wasteItems** object 
- Line 491:<p>
  updated description for **sourceOfComponents**
- Line 509/511/514:<p>
  changed component **name** to **code**
- Line 513:<p>
  updated description of POP to include POP code
- Line 653:<p>
  updated business rule
- Line 655:<p>
  updated POP example with codes instead of names
- Line 658/9:<p>
  introduced **minimum** and **exclusiveMinimum**  to concentration fields
- Line 661:<p>
  updated business rule
- Line 664:<p>
  updated description and business rule for list of POP components
- Line 672:<p>
  removed **containsHazardous** to **wasteItem** object
- Line 684:<p>
  updated description of **sourceOfComponents**
- Line 699:<p>
  improved description and links to waste information sites
- Line 719:<p>
  added name to required for components of **hazCodes**
- Line 729:<p>
  added **minimum, exclusiveMinimum** and updated description for concentration of hazardous material
- Line 749:<p>
  updated description for carrier **registrationNumber**
- Line 772:<p>
  updated description for **reasonForNoRegistrationNumber**
- Line 798:<p>
  updated description for **vehicleRegistration**
- Line 835:<p>
  updated description for broker **registrationNumber**
- Line 880:<p>
  updated description for receiver **authorisationNumbers**
- Line 936:<p>
  updated description, business rule and example fields for receiver **regulatoryPositionStatements**
- Line 956:<p>
  updated and improved links to description of **disposalOrRecoveryCode**
- Line 983:<p>
  introduced **minimum** and **exclusiveMinimum** to amount fields
- Line 998:<p>
  changed **validationResult** example field to wasteItems[0].disposalOrRecoveryCodes
- Line 1009:<p> 
  changed address **postCode** to **postcode**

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
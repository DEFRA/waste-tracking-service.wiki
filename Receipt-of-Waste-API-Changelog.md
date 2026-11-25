# Receipt of Waste API Changelog 
Use this Changelog to learn about API specification schema and documentation changes.
## 07 November 2025 - December 12 2025
### Features

- Line 06-23:<p>
  description changed to include new GET methods
  ![alt text](https://github.com/DEFRA/waste-tracking-service/blob/main/changelog/api_new_gets.png)
- Line 40:<p>
  schema changed to include example as part of properties
- Line 76-78:<p>
  waste tracking id section and example removed
- Line 89-280:<p>
  new GET methods introduced. See Line 06 above.
- Line 284/281/298/301:<p>
  **receiveMovementRequest** description changed **organisationApiId** to **apiCode**
- Line 313-326:<p>
  new description for **hazardousWasteConsignmentCode**
- Line 334-366:<p>
  **reasonForNoConsignmentCode** description updated
- Line 400:<p>
  **specialHandlingRequirements** description updated
- Line 425/426:<p> 
  moved **containsPops** and **containsHazardous** to **wasteItems object**
- Line 434-440:<p>
  updated EWC description
- Line 444:<p>
  **wasteDescription** description updated with new Note.
- Line 466/486:<p>
  updated **numberOfContainers** description
- Line 466/486/489:<p>
  updated **typeOfContainers** description
- Line 491/492:<p>
  moved **Pops** to **wasteItems** object
- Line 495:<p>
  updated description for **containsPops**
- Line 498:<p>
  moved Pops to **wasteItems** object 
- Line 505:<p>
  updated enum field and description for **sourceOfComponents**, changed CARRIER_PROVIDED to PROVIDED_WITH_WASTE
- Line 526/531:<p>
  changed component **name** to **code**<br>
  updated description of POP to include POP code<br>
  codes now presented in a table<br>
  updated business rule<br>
  updated POP example with code instead of name
- Line 673/674:<p>
  introduced **minimum** and **exclusiveMinimum**  to concentration fields
- Line 676<p>
  updated business rule
- Line 681:<p>
  updated description and business rule for list of POP components
- Line 694:<p>
  removed containsHazardous from required field
  moved **containsHazardous** to **wasteItem** object
- Line 699/703/713:<p>
  updated enum and description of **sourceOfComponents** changed CARRIER_PROVIDED to PROVIDED_WITH_WASTE<br>
  updated example
- Line 717-723:<p>
  updated description to **hazCodes**<br>
  updated link to docs<br>
  updated example 
- Line 731:<p>
  added name to required for components of **hazCodes**
- Line 741/742/746:<p>
  added **minimum, exclusiveMinimum** and updated description and example for concentration of hazardous material
- Line 762:<p>
  updated description for carrier **registrationNumber**
- Line 786:<p>
  updated description for **reasonForNoRegistrationNumber**
- Line 793/795/796:<p>
  Updated business rule
- Line 817:<p>
  updated description format for **vehicleRegistration**
- Line 858/865/870/876:<p>
  updated description and example for broker **registrationNumber**
- Line 894:<p>
  updated field name from **authorisationNumbers** to **authorisationNumber**<br>
  removed type, minItems and item<br>
  updated description for receiver **authorisationNumber**<br>
- Line 948:<p>
  updated description, business rule and example fields for receiver **regulatoryPositionStatements**<br>
  inserted 'minimum' in items field<br>
- Line 975:<p>
  updated, reformatted and removed external links in description of **disposalOrRecoveryCode**
- Line 1170:<p>
  introduced **minimum** and **exclusiveMinimum** to amount fields
- Line 1185:<p>
  changed **validationResult** example field to wasteItems[0].disposalOrRecoveryCodes
- Line 1252-1253:<p>
  removed complete validation object with "errorType": "MinItems", from **responses**  
  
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

## 07 April 2026
### Features

- Line 25, 95, 179, 238, 289, 334:<p>
  Changes to the URL in example API calls updated<p>
  From https://waste-movement-external-api.api.dev.cdp-int.defra.cloud/ to:
  https://waste-tracking.api.defra.gov.uk/<p>
- Line 406, 407:<p>
  Improved description of XXXXXX format hazardousWasteConsignmentCode
- Line 530:<p>
  Improve distinction between Waste Items and number of EWC codes applied to each item<p>

## 19th May 2026
### Features

- Line 27, 28:<p>
    added: - url: https://waste-tracking.integration.api.defra.gov.uk<p>
    description: External test environment <p>
- Line 861:<p>
  authorisationNumber SEPA added four new codes<p>
  WML/W/9999999/99, WML/N/9999999/99, WML/E/9999999/99, EAS/P/999999<p>

## 4th June 2026
### Features  

- Line 418:<p>
  Changed ""If any wasteItems.ewcCodes provided are considered “not hazardous” receiveMovementRequest.hazardousWasteConsignmentCode is not required."<p>
  "If all wasteItems.ewcCodes provided are considered “not hazardous” receiveMovementRequest.hazardousWasteConsignmentCode is not     required."<p>

## 10th/23rd July 2026
### Features  

- Line 857- 862:<p>
  Updated receiver.authorisationNumber to include 5 digit numbers and improved description:
  ![alt text](https://github.com/DEFRA/waste-tracking-service/blob/main/changelog/authnumber-changes.png)
  <p>

 - Line 33 and 59:<p>
   Updated descriptions for POST and PUT methods.
   <p>

## 24th Aug 2026
### Features  

- Line 40 -42: <p>
  Introduced new header to PUT and POST responses.<p>
```code
   headers:
     service-charge-expiry-date:
       $ref: "#/components/headers/service-charge-expiry-date"
```
## 7th September 2026
### Features 

- Line 890 <p>
  Updated receiver.authorisationNumber
  
  EAWML99999, WML99999, EAWML999999, WML999999, EXX9999XX, EPR/XX9999XX

  For Mobile Deployments (D’s prefix deployment numbers as part of permit numbers) 

  XX9999XX/D9999, XX9999XX/D99999, EPR/XX9999XX/D9999, EPR/XX9999XX/D99999

## 5th October 2026
### Features 

- Line 102<p>
  Introduced new Endpoint:
  POST /production-approval-tests<p>
  ![alt text](https://github.com/DEFRA/waste-tracking-service/blob/main/changelog/api_post_approval_tests.png)


- Line 571<p>
  /production-approval-tests schemas:<p>
- patScenario, patResult, patSubmissionResponse


## 21st October 2026
### Features 

- Line 874<p>
  Introduced new 'concentrationOperator' field:
  Indicates how the actual concentration compares with the value provided in concentration.<p>
  "<" means the actual concentration is less than the supplied value.<p>
  ">" means the actual concentration is greater than the supplied value.<p>


## 19th November 2026
### Features 

- Line 1027<p>
  Introduced new value for reasonForNoRegistrationNumber in API Specification.<p>
  FIXED_CONVEYANCE - Waste moved by a fixed conveyance system, such as a conveyor, pipeline or similar infrastructure, where a waste carrier registration is not required.


## 19th November 2026
### Features 

- Line 877 and 978<p>
  Introduced new nullable value for concentrationOperator. This affects receivers submitting movements that include any POPs or Hazardous concentration Waste items


## 19th November 2026
### Features 

- Line 1016 and 1109<p>
  New SEPA rgistrationNumber numbers. EAS/P/9999999
  WCR/ZZZZZZ – where ZZZZZZ is a 6-character combination of letters and numbers, for example, WCR/02bd5f, plus<p>
  EAS/R/9999999, SCO/999999/B, SCO/999999/CB, SEA/999999/CB, SNO/999999/CB, SWE/999999/CB


## 19th November 2026
### Features 

 - Line 246<p>
   Introduces European Waste Catalogue (EWC) codes that meet new EU legislation for Northern Ireland. These new codes will also be  included in GET ewc-codes method.




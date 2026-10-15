# Receipt of Waste API Codes for Testing and Production Changelog 
Use this Changelog to learn about all API Codes for Testing and Production documentation changes.

##  July 28th 2026
### Features 

- Line 63 <p>
  10. 75ff9140-8617-406e-9163-2ba4907e645b**2** rogue number '2' at end of code. Changed to:<p>
  10. 75ff9140-8617-406e-9163-2ba4907e645b

##  August 24th 2026
### Features

Updated the appropriate text for `apiCode` description in the page: API codes for Testing and Production.
- Line 7 - 14 <p>

## What are the Production and Testing API Codes?

The production API Code (apiCode) is a mandatory (uuid) field used in a Request Body (receiveMovementRequest) of the Receipt API POST or PUT request. It is a unique sixteen byte identifier for the receiving organisation. 

[![API Code listed in API Specifaction (api-apiCode.png)](api-apiCode.png)
### Using the API Code
- When software developers begin testing their software against the API, they need to provide a ["Dummy" Test Code](#dummy-test-codes).
- Once developers have been granted access to the Receipt of Waste API production environment, the Defra Team will issue receivers with an initial <b>Production API Code</b>. This is passed to software developers so that they can set up a working connection to the Receipt of Waste Production service. An organisation can have one or more apiCode. Following receipt of the initial apiCode, the apiCodes for an organisation are produced and managed by that organisation. 


##  September 3rd 2026
### Features

- Line 65}: <p>
  Dummy Code for error code 402 Unpaid Response
  To test the 402 error response for the `service charge payment expiry date`, a single dummy code is available to test in a POST or PUT request.


##  October 14th 2026
### Features<p>
 
- Line 13: <p>
  Replaced second bullet point in section <b>Using the API Code</b>.<p>
  Once developers have been granted access to the Receipt of Waste API production environment they can begin onboarding waste organisations. The waste    organisation must [register](https://www.gov.uk/guidance/report-receipt-of-waste) to report receipt of waste. After registration the waste organisation will be provided with an apiCode (API code). The apiCode is passed to software developers so that they can set up a working connection to the Receipt of Waste Production service. An organisation can have one or more apiCodes. Following receipt of the initial apiCode, the apiCodes for an organisation are produced and managed by that organisation. 
    

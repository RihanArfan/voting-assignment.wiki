Several security measures were considered in the development of this application.

## Electoral fraud

In order to tackle electoral fraud, numerous considerations were made. What I wanted to prevent is someone knowing details about an individual being able to vote on their behalf without consent.

My original idea was to require personal details such as full name, address and national insurance number. The issue is that all these details may be known by entities such as an employer.

To authenticate votes, what I settled on is a unique token/password per user per election which is required before requesting additional data. These would be provided via post to in-person voters, or email to online voters.

After entering a token, a user must enter ID such as their passport or national insurance number. After successful validation, they are then able to vote for a party.

## GDPR

In a production setting, all details regarding a user would be handled by a separate microservice and database. Due to time constrains and to reduce complexity for a proof-of-concept assignment, I have decided to contain all data, including what would be sensitive user, in a single database.

Currently, tables include:

-   Election
-   NationalInsurance
-   Party
-   Passport
-   Token
-   User
-   Vote

However, all the application would need to hold if it was properly built for a production environment is:

-   Election
-   Party
-   Token
-   Vote

To adhere with GDPR, this application should hold as little user-identifiable information as possible. National insurance, passport and all residents of a country would be held by separate systems which this application would rely on. This keeps data in a singular place so there is a source of truth and nothing to keep in sync, and reduces attack vectors. All the application is concerned about is user IDs.

The UK Government have a single-sign-on service for digital identity already, and a separate system to validate identity with national insurance or passport. I presume other countries would have a similar solution in place, which can be utilized. A common abstraction of those APIs can be made available in the application to ensure that the application supports multiple different deployments for different customer needs with no change for the actual logic of the application.

## XSS

XSS is mitigated as .NET Core sanitizes data being rendered. No 3<sup>rd</sup> party scripts are loaded. One script is loaded, and an integrity hash can be added to the import to ensure the file hasn't been tampered with before executing it on the client. This script only provides accessibility improvements, so could be removed altogether, reducing surface area for attack.

## CSRF

POST Login and Vote both validate CSRF tokens to prevent cross site request forgery.

## Token Validation

A token generated for an in-person vote can only be used by the application if it is running in voting booth mode, rather than online mode, and vise versa.

## Server Side Validation

All validation occurs on the server, even if it's already happened on the client. This prevents bad actors from performing actions they should not be able to, such as vote for non-existent parties or enter tokens the wrong format.
Several security measures were considered in the development of this application.

# Electoral fraud

In order to tackle electoral fraud, numerous considerations were made. What I wanted to prevent is someone knowing details about an individual being able to vote on their behalf without consent. 

My original idea was to require personal details such as full name, address and national insurance number. The issue is that all these details may be known by entities such as an employer.

To authenticate votes, what I settled on is a unique token/password per user per election which is required before requesting additional data. These would be provided via post to in-person voters, or email to online voters.

After entering a token, a user must enter ID such as their passport or national insurance number. After successful validation, they are then able to vote for a party.

# Data

In a production setting, all details regarding a user would be handled by a separate microservice and database. Due to time constrains and to reduce complexity for a proof-of-concept assignment, I have decided to contain all data, including what would be sensitive user, in a single database.

Currently, tables include:
- Election
- NationalInsurance
- Party
- Passport
- Token
- User
- Vote

However, all the application would need to hold if it was properly built for a production environment is:
- Election
- Party
- Token
- Vote

National insurance, passport and all residents of a country would be held by separate systems which this application would rely on. This keeps data in a singular place so there is a source of truth and nothing to keep in sync, and reduces attack vectors. All the application is concerned about is user IDs.

The UK Government have a single-sign-on service for digital identity already, and a separate system to validate identity with national insurance or passport. I presume other countries would have a similar solution in place.

The project only asks for a token, but for added security the post code could also be requested while signing in to greatly prevent the chance of brute-force.
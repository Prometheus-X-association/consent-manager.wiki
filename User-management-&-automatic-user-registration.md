# User management

Individuals have accounts in their Personal Data Intermediary (PDI) which is represented by this Consent-Manager. This global account represents the account with which they authenticate to the PDI and manage all of their consents from a central place.

In some cases however, individuals might not yet have an account when needing to grant their consent for a data sharing on their personal data to take place. In these cases, the consent-manager is prepared to handle various cases to automate the user registration process.

## User vs. User Identifier

In the consent manager, it's essential to distinguish between a User and a User Identifier:

* **User Identifier**: Acts as a unique ID within a participant's system, facilitating communication with the consent manager.
* **User**: Represents a global account within the Personal Data Intermediary (PDI) for managing consents and identities across various participant applications.

> User Identifiers are held by Users. This is how one can identify how two user identifiers, even with non-matchin emails, actually represent the same individual. The different scenarios below present how these associations take place depending on the different possibilities and use cases.

## User Identifier Registration

When a participant of the dataspace registers their user to the consent-manager (PDI), this creates a user identifier. When this process is triggered, the consent manager runs several checks:
### Check if there is another user identifier that has the same email
#### If a user identifier is found
* If there is a user associated with this user identifier, it simply adds the new user identifier to that user
* If there is no user associated with the user identifier, it creates a new user and adds both user identifiers to it
#### If no user identifier is found
* It doesn't create a new user

## Consent Flows
### Case 1: No User Identifier or User Database in Data Consumer Participant
1. Individual grants consent from Data Provider or PDI.
2. Consent manager doesn't find a User Identifier due to the absence of a registered user.
3. If the resource lacks a user database, the consent manager creates a User Identifier for the Data Consumer using the provided email.
4. The consent manager communicates with the Data Consumer's dataspace connector to register the User Identifier.
5. Depending on whether a User is attached to the Data Provider's User Identifier:
  * If no User is attached, a new User is created, and both User Identifiers are associated.
  * If a User is attached, the new User Identifier is added to the existing User.

### Case 2: User Identifier with Different Email in Data Consumer Participant
1. Individual grants consent and provides the email used in the Data Consumer application.
2. Consent manager finds the Data Consumer's User Identifier associated with the provided email.
3. Depending on the scenario:
  * If the Data Provider's User Identifier has a User attached and the Data Consumer's User Identifier doesn't:
    * An email is sent to the individual to trigger account association.
  * If the Data Provider's User Identifier doesn't have a User attached and the Data Consumer's User Identifier does:
    * An email is sent to the individual to trigger account association.
  * If both User Identifiers have Users attached:
    * The consent manager merges the User Identifiers based on certain criteria.

The following diagram allows to visualise the different scenarios
```mermaid
sequenceDiagram
    participant Individual
    participant ConsentManager

    Individual->>ConsentManager: Grants consent
    ConsentManager-->>ConsentManager: Find User Identifier
    ConsentManager-->>ConsentManager: User Identifier found
    alt User Identifier from Data Provider has User attached
        ConsentManager->>Individual: Send email to trigger association
    else User Identifier from Data Consumer has User attached
        ConsentManager->>Individual: Send email to trigger association
    else User Identifiers from both have Users attached
        ConsentManager->>Individual: Send email for merge confirmation
    end
```

### Case 3: User Identifiers with Same Email but No User Attached
1. Consent manager creates a new User.
2. Both User Identifiers are associated with the new User.
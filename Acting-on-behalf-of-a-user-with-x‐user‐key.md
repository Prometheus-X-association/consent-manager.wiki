In the data space, a participant can call the consent-manager on behalf of one of its users, for example to list the user's consents or to grant a consent from the participant's own application. To do so, the participant sends the user's **User Identifier** in the `x-user-key` header.

The `x-user-key` header alone is no longer enough. The participant must now also authenticate itself, and it can only use the User Identifiers it has registered itself.

> :warning: If you use the Prometheus-X Dataspace Connector and its `/private/consent/...` endpoints, the connector handles all of this for you. This page is for participants calling the consent-manager directly from their backend.

## What changed

* **Before**: any request with a valid `x-user-key` header was accepted.
* **Now**: the request must carry both the `x-user-key` header and the participant's `Authorization` header. The consent-manager checks that the User Identifier is attached to the authenticated participant.

In other words:

* `x-user-key` tells the consent-manager **which user** the request is about.
* `Authorization` proves **which participant** is making the request.

> A participant can only use the User Identifiers it created through user registration. Using the User Identifier of another participant is refused, even for the same individual.

## How to authenticate

### 1. Get a participant token

**POST Request:**

Endpoint: `/v1/participants/login`

Description: Authenticates the participant with its credentials and returns a JWT valid for one hour.

Example Request:

```http
POST /v1/participants/login HTTP/1.1
Host: YOUR_CONSENT_MANAGER_ENDPOINT
Content-Type: application/json

{
	"clientID": "YOUR_SERVICE_KEY",
	"clientSecret": "YOUR_SECRET_KEY"
}
```

<details>
    <summary>Example response</summary>

```json
{
	"success": true,
	"jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
	"message": "Successfully retrieved JWT for authenticating requests to the API"
}
```

</details>

> The consent-manager also accepts a JWT signed by the connector with the participant's `clientSecret` and carrying its `serviceKey`. This is what the Dataspace Connector uses.

### 2. Register your user (once)

The User Identifier is created when the participant registers its user to the consent-manager. It is attached to the participant that made the request.

**POST Request:**

Endpoint: `/v1/users/register`

Headers:

- `Authorization` (required): `Bearer <participant token>`

Description: Creates a User Identifier for the user and attaches it to the participant. The `_id` of the returned User Identifier is the value to send in `x-user-key`.

> See [User management & automatic user registration](https://github.com/Prometheus-X-association/consent-manager/wiki/User-management-&-automatic-user-registration) for how User Identifiers are associated with Users.

### 3. Call the consent-manager on behalf of the user

Send both headers on every request.

Headers:

- `Authorization` (required): `Bearer <participant token>`
- `x-user-key` (required): the User Identifier of the user, as created by this participant

Example Request:

```http
GET /v1/consents/me HTTP/1.1
Host: YOUR_CONSENT_MANAGER_ENDPOINT
Authorization: Bearer YOUR_PARTICIPANT_TOKEN
x-user-key: YOUR_USER_IDENTIFIER
```

The following diagram allows to visualise the checks made by the consent-manager

```mermaid
sequenceDiagram
    participant Participant
    participant ConsentManager

    Participant->>ConsentManager: POST /participants/login
    ConsentManager-->>Participant: Participant token (JWT)
    Participant->>ConsentManager: Request with Authorization + x-user-key
    ConsentManager-->>ConsentManager: Find User Identifier
    ConsentManager-->>ConsentManager: Authenticate participant
    alt Authorization header is missing or invalid
        ConsentManager-->>Participant: 401
    else User Identifier is attached to another participant
        ConsentManager-->>Participant: 403
    else User Identifier is attached to the participant
        ConsentManager-->>Participant: Response limited to the participant's consents
    end
```

## What the participant can access

A participant acting on behalf of a user only reaches the consents it is a party to, as **data provider** or **data consumer**.

* Listing the user's consents only returns the consents involving the participant.
* Reading or acting on a consent between other participants (get, revoke, refuse, terminate, re-confirm, trigger the data exchange) returns `404`, as if the consent did not exist.
* Routes managing the user's account itself (for example `/v1/users/me` or the guardianship routes) are not available with `x-user-key` and return `403`. These are reserved to the individual, authenticated to the PDI.

## Endpoints accepting x-user-key

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/v1/consents/me` | List the consents of the user |
| GET | `/v1/consents/me/:id` | Get a consent of the user |
| GET | `/v1/consents/exchanges/user` | Get the exchanges available to the user |
| GET | `/v1/consents/privacy-notices/:privacyNoticeId` | Get a privacy notice |
| GET | `/v1/consents/:userId/:providerId/:consumerId` | Get the privacy notices between two participants |
| GET | `/v1/consents/:userId/:providerURI/:consumerURI/:contractURI` | Get the privacy notices of a contract |
| POST | `/v1/consents` | Give consent |
| POST | `/v1/consents/user` | Give consent as the user |
| POST | `/v1/consents/:consentId/data-exchange` | Trigger the data exchange |
| POST | `/v1/consents/:consentId/refuse` | Refuse a consent |
| POST | `/v1/consents/:consentId/re-confirm` | Re-confirm a consent |
| POST | `/v1/consents/:consentId/terminate` | Terminate a consent |
| DELETE | `/v1/consents/:id` | Revoke a consent |

## Errors

| Status | Message | Cause |
| --- | --- | --- |
| 401 | `x-user-key requires the participant Authorization header` | The `Authorization` header is missing |
| 401 | `Invalid or expired token` | The participant token is invalid or older than one hour |
| 401 | `User Identifier does not exists in the consent manager.` | The `x-user-key` value is not a known User Identifier |
| 403 | `This user identifier is not attached to the participant` | The User Identifier was created by another participant |
| 403 | `Not available to a participant acting on behalf of a user` | The route manages the user's account and is reserved to the individual |
| 404 | `Consent not found` | The participant is neither the data provider nor the data consumer of the consent |

## Migration

For consent-manager operators, a temporary environment variable allows connectors that are not updated yet to keep working:

```
ALLOW_UNAUTHENTICATED_USER_KEY=false
```

* `false` (default): `x-user-key` without the participant `Authorization` header is refused with `401`.
* `true`: `x-user-key` is accepted without the `Authorization` header. The request stays limited to the consents of the participant the User Identifier is attached to, and a warning naming that participant is logged at every call.

> :warning: This variable is a temporary bridge and is meant to be removed. Update your connectors and keep it to `false`.

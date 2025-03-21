## How to run tests

Follow this [link](https://github.com/Prometheus-X-association/consent-manager?tab=readme-ov-file#consent-agent-tests) to run the tests suite.

## Consent routes

| Test Case | Test Description | Prerequisites | Inputs | Expected Outcome |
|-----------|------------------|---------------|--------|------------------|
| #1 | Should get available exchanges | User must be logged in with valid credentials | N/A | The response body contains properties "participant" and "exchanges". |
| #2 | Should get the privacy notices | User must be logged in with valid credentials | User ID: `<userId>`, Provider Base64: `<providerBase64>`, Consumer Base64: `<consumerBase64>` | The response body is not empty and contains property "_id". |
| #3 | Should get a privacy notice by id | User must be logged in with valid credentials | Privacy Notice ID: `<privacyNoticeId>` | The response body contains property "_id" equal to `<privacyNoticeId>`. |
| #4 | Should give consent | User must be logged in with valid credentials | Privacy Notice ID: `<privacyNoticeId>`, Data Processing ID: `<dataProcessingId>` | The response body contains property "eventState" equal to "consent given". |
| #5 | Should resume consent | User must be logged in with valid credentials | Consent ID: `<consentId>`, Internal ID: `<providerUserIdentifier>`, Email: `<testUser1.email>` | The response status is 400. |
| #6 | Should trigger data exchange | User must be logged in with valid credentials | Consent ID: `<consentId>` | The response body contains property "message" indicating success. |
| #7 | Should revoke consent | User must be logged in with valid credentials | Consent ID: `<consentId>` | The response body contains property "eventState" equal to "consent revoked". |
| #8 | Should generate pdi-iframe | User must be logged in with valid credentials | N/A | The response status is 302. |
| #9 | Should generate pdi-iframe by privacy notice Id | User must be logged in with valid credentials | Privacy Notice ID: `<privacyNoticeId>` | The response status is 302. |
| #10 | Should get user available exchanges | User must be logged in with valid credentials | Participant ID: `<providerId>` | The response body contains property "selfDescription" equal to `<selfDesc_providerId>`. |
| #11 | Should get user privacy notices by contract | User must be logged in with valid credentials | User ID: `<userId>`, Provider User Identifier: `<providerUserIdentifier>`, Contract Base64: `<contractbase64>` | The response body contains property "dataProvider" equal to `<selfDesc_providerId>`. |
| #12 | Should get user privacy notice by id | User must be logged in with valid credentials | Privacy Notice ID: `<privacyNoticeId>` | The response body contains property "_id". |
| #13 | Should give consent user | User must be logged in with valid credentials | Privacy Notice ID: `<privacyNoticeId>` | The response body contains property "eventState" equal to "consent given". |
| #14 | Should get user consents by user | User must be logged in with valid credentials | N/A | The response body contains property "consents" with the first record's "recordId" equal to `<consentId>`. |
| #15 | Should get user consents by participant | User must be logged in with valid credentials | Participant User Identifier: `<providerUserIdentifier>` | The response body contains property "consents". |
| #16 | Should attach token to consent | User must be logged in with valid credentials | Consent ID: `<consentId>`, Token: `<token>` | The response body contains property "message" indicating success. |
| #17 | Should validate the consent | User must be logged in with valid credentials | Consent ID: `<consentId>`, Token: `<token>` | The response body contains property "verified" equal to true. |
| #18 | Should not get user consents with no authorization | N/A | N/A | The response status is 401. |
| #19 | Should not get available exchanges with no authorization | N/A | N/A | The response status is 401. |
| #20 | Should not get user available exchanges for a non-existent participant | User must be logged in with valid credentials | Participant ID: `<nonExistentId>` | The response status is 500. |
| #21 | Should not get privacy notices by participant with no authorization | N/A | N/A | The response status is 401. |
| #22 | Should not get user privacy notices with no authorization | N/A | N/A | The response status is 401. |
| #23 | Should not get privacy notice by a non-existent id | User must be logged in with valid credentials | Non-existent ID: `<nonExistentId>` | The response status is 404. |
| #24 | Should not give consent with no authorization | N/A | N/A | The response status is 401. |
| #25 | Should not trigger data exchange for a non-existent consent | User must be logged in with valid credentials | Non-existent Consent ID: `<nonExistentId>` | The response status is 404. |
| #26 | Should not attach token to a non-existent consent | User must be logged in with valid credentials | Non-existent Consent ID: `<nonExistentId>`, Token: `<token>` | The response status is 404. |
| #27 | Should not validate the consent with a token not attached to consent | User must be logged in with valid credentials | Consent ID: `<consentId>`, Not Attached Token: `<notAttachedToken>` | The response body contains property "error" indicating token mismatch. |

## Consent Agent

| Test Case | Test Description | Prerequisites | Inputs | Expected Outcome |
|-----------|------------------|---------------|--------|------------------|
| #1 | Should get 401 unauthorized | User is not logged in | N/A | The response body contains an object with a message: "Authorization header missing or invalid". |
| #2 | Should not get a configuration from non-existent profile | User must be logged in with valid credentials | N/A | The response body contains an object with an error: "Profile not found". |
| #3 | Should get a configuration from profile | User must be logged in with valid credentials | User ID: `<string>` | The response body contains an object with property "allowRecommendations" set to true. |
| #4 | Should update a configuration from profile | User must be logged in with valid credentials | User ID: `<string>`, Configurations: { allowRecommendations: `<boolean>`} | The response body contains an object with property "configurations" that includes "allowRecommendations" set to true. |
| #5 | Should get recommendations from profile | User must be logged in with valid credentials | User ID: `<string>` | The response body is an array of recommendations. |
| #6 | Should get data exchanges recommendations from profile | User must be logged in with valid credentials | User ID: `<string>` | The response body is an array of data exchanges recommendations. |
| #7 | Should get preferences from profile | User must be logged in with valid credentials | User ID: `<string>` | The response body is an array of preferences. |
| #8 | Should handle adding preference to profile | User must be logged in with valid credentials | Preference: `<preference>` | The response body is an array containing the added preference with a valid ID. |
| #9 | Should get preference by id for profile | User must be logged in with valid credentials | User ID: `<string>`, Preference ID: `<string>`| The response body is an array containing the preference with the specified ID. |
| #10 | Should handle updating a preference from profile | User must be logged in with valid credentials | User ID: `<string>`, Preference ID: `<string>`, Updated Preference: { asDataProvider: { authorizationLevel: `<string>` } } | The response body is an array containing the updated preference with the specified ID. |
| #11 | Should handle delete a preference from profile | User must be logged in with valid credentials | User ID: `<string>`, Preference ID: `<string>` | The response body is an array confirming the deletion of the preference. |
| #12 | Should get a profile from URI | User must be logged in with valid credentials | User ID: `<string>` | The response body contains an object with properties "_id" and "uri" matching the user ID. |
| #13 | Should get all profiles | User must be logged in with valid credentials | N/A | The response body is an array of profiles. |
| #14 | Should get a match for a profile | User must be logged in with valid credentials | User ID: `<string>`, Participant: `<participant>` | The response body is equal to false. |
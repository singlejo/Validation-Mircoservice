Microservice 2: Validation Microservice

Description: This microservice handles validating user configuration settings before they are saved or used by the main application. The service checks that all required fields exist, validates data types, and verifies that values stay within acceptable ranges. This prevents corrupted or invalid settings from being stored in the system.



How to request data:

To validate a configuration, the main program sends an HTTP POST request to the validation endpoint with a JSON object containing the configuration information.



Example Call:

config = {

    "name": "volume",

    "value": 50,

    "type": "integer"

}



How to receive data:

When the microservice finishes processing the request, it returns an HTTP response containing a JSON message. The response includes a status code showing whether validation succeeded or failed.



200 = Validation successful

400 = Invalid configuration or missing required fields

Example Call:

{

    "status": "success",

    "message": "Configuration validated"

}





UML Sequence Diagram

MS->>Validation API: HTTP POST /api/validate

activate Validation API



Validation API->>Validation API: Check Required Fields

Validation API->>Validation API: Validate Type and Range



Validation API->>Storage: Save Valid Configuration

Storage-->>Validation API: Confirmation



Validation API-->>MS: HTTP Response (JSON)
# Validation-Mircoservice
# Validation-Mircoservice
# Validation-Mircoservice

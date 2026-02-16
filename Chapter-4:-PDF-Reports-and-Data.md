## Introduction
Once the scan process is completed successfully using the GaragePro Android SDK, you can access detailed scan data and our PDF reports through GaragePro APIs. These APIs provide seamless integration for accessing diagnostic information and generating comprehensive reports.  
The GaragePro API is organized around REST. Our API has predictable, resource-oriented URLs, and uses HTTP response codes to indicate API errors. We use built-in HTTP features, like HTTP authentication and HTTP verbs, which are understood by off-the-shelf HTTP clients. JSON is returned by all API responses, including errors.  

### Getting Started Guide
To start using the GaragePro API, you need to make sure the following steps are followed -  
* You must use a valid Authentication Token to send requests to the API endpoints. You can get your Authentication Token from Authentication API.
* The API only responds to HTTPS-secured communications. Any requests sent via HTTP, return an HTTP 301 redirect to the corresponding HTTPS resources.
* The API returns request responses in JSON format. When an API request returns an error, it is sent in the JSON response as an error key.  

### API Headers
In each API, except the Authentication API, the following set of headers need to be passed - 
1. **'Content-Type'** -> application/json
2. **'Accept'** -> application/json 
3. **'X-User-Email'** -> Email ID of the developer
4. **'X-User-Token'** -> Authentication Token, returned as a response from the authentication API


## Webhooks
You can also set up a webhook with GaragePro to get updates on which function is being used in the GaragePro SDK by a inspector/mechanic.  

### Setup
You need to provide us the the webhook url and we will configure that in our GaragePro server. When a new event is created, a POST request is made to the callback URL you added to your GaragePro account.  

### Specifications
* Method: POST
* Header **'Content-Type'** -> application/json
* There should not be any authentication token to receive the webhook

Sample Body:   

    {
        "function_used": "report",
        "function_id": 12345,
        "report_url": "https://carpminspectionreports.s3.amazonaws.com/mechanic/reports/reports/003/069/889/original/Lovish__1671299055.pdf?1671299071",
        "mechanic_email": "lovishchoudhary91@gmail.com",
        "license_plate": "TEST-123"
    }
  
**50X response**  
An HTTP 50X response from our server indicates that there is an unexpected spike or there is some internal error in API. The server is usually operational within the next five minutes. If the outage persists or you receive any other form of an HTTP 5XX error, contact us at fix@carpm.in.  


## GaragePro API Endpoints
### 1. Authentication API - POST request
This request is used to generate an authentication token for the user, which will be used to access every other APIs.  
    
    // Request Headers
    Content-Type => application/json
    Accept => application/json
    
    
    {{url}}/users/sign_in
    
    
    // Body
    {
        "user": {
            "email": "lovishiit+garager@gmail.com",
            "password": "12345678"
        }
    }
  

### 2. All Reports API - GET request
This request is used to get all the scan data and pdf reports data for the signed user.  
    
    // Request Headers
    Content-Type => application/json
    Accept => application/json
    X-User-Email => {{email}}
    X-User-Token => {{authentication_token}}
    
    
    {{url}}/mechanic/reports/history?offset=10
    
    
    // Query Parameter
    offset => number (Optional)
  
### 3. Report Details API - GET request
This request is used to get all the details about a particular report for the signed user.  
    
    // Request Headers
    Content-Type => application/json
    Accept => application/json
    X-User-Email => {{email}}
    X-User-Token => {{authentication_token}}
    
    
    {{url}}/mechanic/reports/get_report?scan_id=3069889
    
    
    // Query Parameter
    scan_id => scan id returned in the onScanCompleted function
  
### 4. User History API - GET request
This API is used to get the complete history for the signed user.  
    
    // Request Headers
    Content-Type => application/json
    Accept => application/json
    X-User-Email => {{email}}
    X-User-Token => {{authentication_token}}
    
    
    {{url}}/user_histories?offset=20
    
    
    // Query Parameter
    offset => number (Optional)

### 5. Sample JSON response - 
{
    "license_plate": "Hyundai3289Scan",
    "report_url": "https://carpminspectionreports.s3.amazonaws.com/mechanic/reports/reports/006/365/962/original/_Hyundai3289Scan_1771228850.pdf?1771228855",
    "car_company": "Hyundai",
    "status": 1,
    "time": "2026-02-16T13:30:55.546+05:30",
    "mechanic_name": null,
    "mechanic_email": "ankit+usb@carpm.in",
    "vin": null,
    "mil_status": false,
    "scan_ended": "automatic_success",
    "faulty_modules": [
        "Engine",
        "Transmission",
        "ABS",
        "BCM",
        "EPS",
        "4WD",
        "Airbag",
        "Battery Management Controller (BMC)",
        "Vehicle Management Control Unit (VMCU)",
        "Low voltage DC converter (LDC)",
        "Tyre pressure monitoring system(TPMS)",
        "Immobilizer",
        "HVAC",
        "Others"
    ],
    "non_faulty_modules": [
        null,
        "Smart Junction Box (SJB)",
        "Instrument Cluster"
    ],
    "code_details": [
        {
            "dtc": "P0123",
            "meaning": "Throttle/Pedal Position Sensor/Switch A Circuit High Input",
            "module": "Engine",
            "status": "Current",
            "descriptions": [
                "The fault code P0123 indicates that there is an issue with the circuit that controls the throttle position sensor or switch for pedal A. This may cause the engine to run poorly or not start at all."
            ],
            "causes": [
                "Faulty throttle position sensor or switch",
                "Short circuit in the wiring or connections",
                "Loose or corroded electrical connections",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty throttle position sensor or switch",
                "Check and repair any damaged wiring or connections",
                "Tighten or clean any loose or corroded electrical connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Reduced engine power or acceleration",
                "Illuminated check engine light",
                "Difficulty starting the engine",
                "Stalling or rough idling"
            ]
        },
        {
            "dtc": "P0505",
            "meaning": "Idle Control System Malfunction",
            "module": "Engine",
            "status": "Current",
            "descriptions": [
                "The fault code P0505 indicates that there is an issue with the Idle Control System. This may cause the engine to perform poorly at an idle or stall altogether."
            ],
            "causes": [
                "Malfunctioning Idle Air Control (IAC) valve",
                "Dirty or clogged throttle body",
                "Vacuum leaks in the intake manifold or hoses",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the Idle Air Control (IAC) valve",
                "Clean or replace the throttle body",
                "Check and repair any vacuum leaks in the intake manifold or hoses",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Engine stalls or runs poorly at an idle",
                "Illuminated check engine light",
                "Fluctuating idle speed",
                "Rough idle or stalling when coming to a stop"
            ]
        },
        {
            "dtc": "P0500",
            "meaning": "Vehicle Speed Sensor Malfunction",
            "module": "Engine",
            "status": "Current",
            "descriptions": [
                "The fault code P0500 indicates that there is an issue with the vehicle speed sensor. This may cause the speedometer to not work properly and can also cause issues with the transmission shifting."
            ],
            "causes": [
                "Faulty vehicle speed sensor",
                "Damaged or corroded wiring connections to the sensor",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty vehicle speed sensor",
                "Check and repair any damaged or corroded wiring connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Speedometer not working or giving incorrect readings",
                "Transmission shifting issues",
                "Illuminated check engine light"
            ]
        },
        {
            "dtc": "P0123",
            "meaning": "Throttle/Pedal Position Sensor/Switch A Circuit High Input",
            "module": "Transmission",
            "status": "Current",
            "descriptions": [
                "The fault code P0123 indicates that there is an issue with the circuit that controls the throttle position sensor or switch for pedal A. This may cause the engine to run poorly or not start at all."
            ],
            "causes": [
                "Faulty throttle position sensor or switch",
                "Short circuit in the wiring or connections",
                "Loose or corroded electrical connections",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty throttle position sensor or switch",
                "Check and repair any damaged wiring or connections",
                "Tighten or clean any loose or corroded electrical connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Reduced engine power or acceleration",
                "Illuminated check engine light",
                "Difficulty starting the engine",
                "Stalling or rough idling"
            ]
        },
        {
            "dtc": "P0505",
            "meaning": "Idle Control System Malfunction",
            "module": "Transmission",
            "status": "Current",
            "descriptions": [
                "The fault code P0505 indicates that there is an issue with the Idle Control System. This may cause the engine to perform poorly at an idle or stall altogether."
            ],
            "causes": [
                "Malfunctioning Idle Air Control (IAC) valve",
                "Dirty or clogged throttle body",
                "Vacuum leaks in the intake manifold or hoses",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the Idle Air Control (IAC) valve",
                "Clean or replace the throttle body",
                "Check and repair any vacuum leaks in the intake manifold or hoses",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Engine stalls or runs poorly at an idle",
                "Illuminated check engine light",
                "Fluctuating idle speed",
                "Rough idle or stalling when coming to a stop"
            ]
        },
        {
            "dtc": "P0500",
            "meaning": "Vehicle Speed Sensor Malfunction",
            "module": "Transmission",
            "status": "Current",
            "descriptions": [
                "The fault code P0500 indicates that there is an issue with the vehicle speed sensor. This may cause the speedometer to not work properly and can also cause issues with the transmission shifting."
            ],
            "causes": [
                "Faulty vehicle speed sensor",
                "Damaged or corroded wiring connections to the sensor",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty vehicle speed sensor",
                "Check and repair any damaged or corroded wiring connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Speedometer not working or giving incorrect readings",
                "Transmission shifting issues",
                "Illuminated check engine light"
            ]
        },
        {
            "dtc": "P0123",
            "meaning": "Throttle/Pedal Position Sensor/Switch A Circuit High Input",
            "module": "ABS",
            "status": "Current",
            "descriptions": [
                "The fault code P0123 indicates that there is an issue with the circuit that controls the throttle position sensor or switch for pedal A. This may cause the engine to run poorly or not start at all."
            ],
            "causes": [
                "Faulty throttle position sensor or switch",
                "Short circuit in the wiring or connections",
                "Loose or corroded electrical connections",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty throttle position sensor or switch",
                "Check and repair any damaged wiring or connections",
                "Tighten or clean any loose or corroded electrical connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Reduced engine power or acceleration",
                "Illuminated check engine light",
                "Difficulty starting the engine",
                "Stalling or rough idling"
            ]
        },
        {
            "dtc": "P0505",
            "meaning": "Idle Control System Malfunction",
            "module": "ABS",
            "status": "Current",
            "descriptions": [
                "The fault code P0505 indicates that there is an issue with the Idle Control System. This may cause the engine to perform poorly at an idle or stall altogether."
            ],
            "causes": [
                "Malfunctioning Idle Air Control (IAC) valve",
                "Dirty or clogged throttle body",
                "Vacuum leaks in the intake manifold or hoses",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the Idle Air Control (IAC) valve",
                "Clean or replace the throttle body",
                "Check and repair any vacuum leaks in the intake manifold or hoses",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Engine stalls or runs poorly at an idle",
                "Illuminated check engine light",
                "Fluctuating idle speed",
                "Rough idle or stalling when coming to a stop"
            ]
        },
        {
            "dtc": "P0500",
            "meaning": "Vehicle Speed Sensor Malfunction",
            "module": "ABS",
            "status": "Current",
            "descriptions": [
                "The fault code P0500 indicates that there is an issue with the vehicle speed sensor. This may cause the speedometer to not work properly and can also cause issues with the transmission shifting."
            ],
            "causes": [
                "Faulty vehicle speed sensor",
                "Damaged or corroded wiring connections to the sensor",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty vehicle speed sensor",
                "Check and repair any damaged or corroded wiring connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Speedometer not working or giving incorrect readings",
                "Transmission shifting issues",
                "Illuminated check engine light"
            ]
        },
        {
            "dtc": "P0123",
            "meaning": "Throttle/Pedal Position Sensor/Switch A Circuit High Input",
            "module": "BCM",
            "status": "Current",
            "descriptions": [
                "The fault code P0123 indicates that there is an issue with the circuit that controls the throttle position sensor or switch for pedal A. This may cause the engine to run poorly or not start at all."
            ],
            "causes": [
                "Faulty throttle position sensor or switch",
                "Short circuit in the wiring or connections",
                "Loose or corroded electrical connections",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty throttle position sensor or switch",
                "Check and repair any damaged wiring or connections",
                "Tighten or clean any loose or corroded electrical connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Reduced engine power or acceleration",
                "Illuminated check engine light",
                "Difficulty starting the engine",
                "Stalling or rough idling"
            ]
        },
        {
            "dtc": "P0505",
            "meaning": "Idle Control System Malfunction",
            "module": "BCM",
            "status": "Current",
            "descriptions": [
                "The fault code P0505 indicates that there is an issue with the Idle Control System. This may cause the engine to perform poorly at an idle or stall altogether."
            ],
            "causes": [
                "Malfunctioning Idle Air Control (IAC) valve",
                "Dirty or clogged throttle body",
                "Vacuum leaks in the intake manifold or hoses",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the Idle Air Control (IAC) valve",
                "Clean or replace the throttle body",
                "Check and repair any vacuum leaks in the intake manifold or hoses",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Engine stalls or runs poorly at an idle",
                "Illuminated check engine light",
                "Fluctuating idle speed",
                "Rough idle or stalling when coming to a stop"
            ]
        },
        {
            "dtc": "P0500",
            "meaning": "Vehicle Speed Sensor Malfunction",
            "module": "BCM",
            "status": "Current",
            "descriptions": [
                "The fault code P0500 indicates that there is an issue with the vehicle speed sensor. This may cause the speedometer to not work properly and can also cause issues with the transmission shifting."
            ],
            "causes": [
                "Faulty vehicle speed sensor",
                "Damaged or corroded wiring connections to the sensor",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty vehicle speed sensor",
                "Check and repair any damaged or corroded wiring connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Speedometer not working or giving incorrect readings",
                "Transmission shifting issues",
                "Illuminated check engine light"
            ]
        },
        {
            "dtc": "P0123",
            "meaning": "Throttle/Pedal Position Sensor/Switch A Circuit High Input",
            "module": "EPS",
            "status": "Current",
            "descriptions": [
                "The fault code P0123 indicates that there is an issue with the circuit that controls the throttle position sensor or switch for pedal A. This may cause the engine to run poorly or not start at all."
            ],
            "causes": [
                "Faulty throttle position sensor or switch",
                "Short circuit in the wiring or connections",
                "Loose or corroded electrical connections",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty throttle position sensor or switch",
                "Check and repair any damaged wiring or connections",
                "Tighten or clean any loose or corroded electrical connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Reduced engine power or acceleration",
                "Illuminated check engine light",
                "Difficulty starting the engine",
                "Stalling or rough idling"
            ]
        },
        {
            "dtc": "P0505",
            "meaning": "Idle Control System Malfunction",
            "module": "EPS",
            "status": "Current",
            "descriptions": [
                "The fault code P0505 indicates that there is an issue with the Idle Control System. This may cause the engine to perform poorly at an idle or stall altogether."
            ],
            "causes": [
                "Malfunctioning Idle Air Control (IAC) valve",
                "Dirty or clogged throttle body",
                "Vacuum leaks in the intake manifold or hoses",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the Idle Air Control (IAC) valve",
                "Clean or replace the throttle body",
                "Check and repair any vacuum leaks in the intake manifold or hoses",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Engine stalls or runs poorly at an idle",
                "Illuminated check engine light",
                "Fluctuating idle speed",
                "Rough idle or stalling when coming to a stop"
            ]
        },
        {
            "dtc": "P0500",
            "meaning": "Vehicle Speed Sensor Malfunction",
            "module": "EPS",
            "status": "Current",
            "descriptions": [
                "The fault code P0500 indicates that there is an issue with the vehicle speed sensor. This may cause the speedometer to not work properly and can also cause issues with the transmission shifting."
            ],
            "causes": [
                "Faulty vehicle speed sensor",
                "Damaged or corroded wiring connections to the sensor",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty vehicle speed sensor",
                "Check and repair any damaged or corroded wiring connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Speedometer not working or giving incorrect readings",
                "Transmission shifting issues",
                "Illuminated check engine light"
            ]
        },
        {
            "dtc": "P0123",
            "meaning": "Throttle/Pedal Position Sensor/Switch A Circuit High Input",
            "module": "4WD",
            "status": "Current",
            "descriptions": [
                "The fault code P0123 indicates that there is an issue with the circuit that controls the throttle position sensor or switch for pedal A. This may cause the engine to run poorly or not start at all."
            ],
            "causes": [
                "Faulty throttle position sensor or switch",
                "Short circuit in the wiring or connections",
                "Loose or corroded electrical connections",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty throttle position sensor or switch",
                "Check and repair any damaged wiring or connections",
                "Tighten or clean any loose or corroded electrical connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Reduced engine power or acceleration",
                "Illuminated check engine light",
                "Difficulty starting the engine",
                "Stalling or rough idling"
            ]
        },
        {
            "dtc": "P0123",
            "meaning": "Throttle/Pedal Position Sensor/Switch A Circuit High Input",
            "module": "Airbag",
            "status": "Current",
            "descriptions": [
                "The fault code P0123 indicates that there is an issue with the circuit that controls the throttle position sensor or switch for pedal A. This may cause the engine to run poorly or not start at all."
            ],
            "causes": [
                "Faulty throttle position sensor or switch",
                "Short circuit in the wiring or connections",
                "Loose or corroded electrical connections",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty throttle position sensor or switch",
                "Check and repair any damaged wiring or connections",
                "Tighten or clean any loose or corroded electrical connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Reduced engine power or acceleration",
                "Illuminated check engine light",
                "Difficulty starting the engine",
                "Stalling or rough idling"
            ]
        },
        {
            "dtc": "P0505",
            "meaning": "Idle Control System Malfunction",
            "module": "Airbag",
            "status": "Current",
            "descriptions": [
                "The fault code P0505 indicates that there is an issue with the Idle Control System. This may cause the engine to perform poorly at an idle or stall altogether."
            ],
            "causes": [
                "Malfunctioning Idle Air Control (IAC) valve",
                "Dirty or clogged throttle body",
                "Vacuum leaks in the intake manifold or hoses",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the Idle Air Control (IAC) valve",
                "Clean or replace the throttle body",
                "Check and repair any vacuum leaks in the intake manifold or hoses",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Engine stalls or runs poorly at an idle",
                "Illuminated check engine light",
                "Fluctuating idle speed",
                "Rough idle or stalling when coming to a stop"
            ]
        },
        {
            "dtc": "P0500",
            "meaning": "Vehicle Speed Sensor Malfunction",
            "module": "Airbag",
            "status": "Current",
            "descriptions": [
                "The fault code P0500 indicates that there is an issue with the vehicle speed sensor. This may cause the speedometer to not work properly and can also cause issues with the transmission shifting."
            ],
            "causes": [
                "Faulty vehicle speed sensor",
                "Damaged or corroded wiring connections to the sensor",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty vehicle speed sensor",
                "Check and repair any damaged or corroded wiring connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Speedometer not working or giving incorrect readings",
                "Transmission shifting issues",
                "Illuminated check engine light"
            ]
        },
        {
            "dtc": "P0123",
            "meaning": "Throttle/Pedal Position Sensor/Switch A Circuit High Input",
            "module": "Battery Management Controller (BMC)",
            "status": "Current",
            "descriptions": [
                "The fault code P0123 indicates that there is an issue with the circuit that controls the throttle position sensor or switch for pedal A. This may cause the engine to run poorly or not start at all."
            ],
            "causes": [
                "Faulty throttle position sensor or switch",
                "Short circuit in the wiring or connections",
                "Loose or corroded electrical connections",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty throttle position sensor or switch",
                "Check and repair any damaged wiring or connections",
                "Tighten or clean any loose or corroded electrical connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Reduced engine power or acceleration",
                "Illuminated check engine light",
                "Difficulty starting the engine",
                "Stalling or rough idling"
            ]
        },
        {
            "dtc": "P0505",
            "meaning": "Idle Control System Malfunction",
            "module": "Battery Management Controller (BMC)",
            "status": "Current",
            "descriptions": [
                "The fault code P0505 indicates that there is an issue with the Idle Control System. This may cause the engine to perform poorly at an idle or stall altogether."
            ],
            "causes": [
                "Malfunctioning Idle Air Control (IAC) valve",
                "Dirty or clogged throttle body",
                "Vacuum leaks in the intake manifold or hoses",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the Idle Air Control (IAC) valve",
                "Clean or replace the throttle body",
                "Check and repair any vacuum leaks in the intake manifold or hoses",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Engine stalls or runs poorly at an idle",
                "Illuminated check engine light",
                "Fluctuating idle speed",
                "Rough idle or stalling when coming to a stop"
            ]
        },
        {
            "dtc": "P0500",
            "meaning": "Vehicle Speed Sensor Malfunction",
            "module": "Battery Management Controller (BMC)",
            "status": "Current",
            "descriptions": [
                "The fault code P0500 indicates that there is an issue with the vehicle speed sensor. This may cause the speedometer to not work properly and can also cause issues with the transmission shifting."
            ],
            "causes": [
                "Faulty vehicle speed sensor",
                "Damaged or corroded wiring connections to the sensor",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty vehicle speed sensor",
                "Check and repair any damaged or corroded wiring connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Speedometer not working or giving incorrect readings",
                "Transmission shifting issues",
                "Illuminated check engine light"
            ]
        },
        {
            "dtc": "P0123",
            "meaning": "Throttle/Pedal Position Sensor/Switch A Circuit High Input",
            "module": "Vehicle Management Control Unit (VMCU)",
            "status": "Current",
            "descriptions": [
                "The fault code P0123 indicates that there is an issue with the circuit that controls the throttle position sensor or switch for pedal A. This may cause the engine to run poorly or not start at all."
            ],
            "causes": [
                "Faulty throttle position sensor or switch",
                "Short circuit in the wiring or connections",
                "Loose or corroded electrical connections",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty throttle position sensor or switch",
                "Check and repair any damaged wiring or connections",
                "Tighten or clean any loose or corroded electrical connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Reduced engine power or acceleration",
                "Illuminated check engine light",
                "Difficulty starting the engine",
                "Stalling or rough idling"
            ]
        },
        {
            "dtc": "P0505",
            "meaning": "Idle Control System Malfunction",
            "module": "Vehicle Management Control Unit (VMCU)",
            "status": "Current",
            "descriptions": [
                "The fault code P0505 indicates that there is an issue with the Idle Control System. This may cause the engine to perform poorly at an idle or stall altogether."
            ],
            "causes": [
                "Malfunctioning Idle Air Control (IAC) valve",
                "Dirty or clogged throttle body",
                "Vacuum leaks in the intake manifold or hoses",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the Idle Air Control (IAC) valve",
                "Clean or replace the throttle body",
                "Check and repair any vacuum leaks in the intake manifold or hoses",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Engine stalls or runs poorly at an idle",
                "Illuminated check engine light",
                "Fluctuating idle speed",
                "Rough idle or stalling when coming to a stop"
            ]
        },
        {
            "dtc": "P0500",
            "meaning": "Vehicle Speed Sensor Malfunction",
            "module": "Vehicle Management Control Unit (VMCU)",
            "status": "Current",
            "descriptions": [
                "The fault code P0500 indicates that there is an issue with the vehicle speed sensor. This may cause the speedometer to not work properly and can also cause issues with the transmission shifting."
            ],
            "causes": [
                "Faulty vehicle speed sensor",
                "Damaged or corroded wiring connections to the sensor",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty vehicle speed sensor",
                "Check and repair any damaged or corroded wiring connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Speedometer not working or giving incorrect readings",
                "Transmission shifting issues",
                "Illuminated check engine light"
            ]
        },
        {
            "dtc": "P0123",
            "meaning": "Throttle/Pedal Position Sensor/Switch A Circuit High Input",
            "module": "Low voltage DC converter (LDC)",
            "status": "Current",
            "descriptions": [
                "The fault code P0123 indicates that there is an issue with the circuit that controls the throttle position sensor or switch for pedal A. This may cause the engine to run poorly or not start at all."
            ],
            "causes": [
                "Faulty throttle position sensor or switch",
                "Short circuit in the wiring or connections",
                "Loose or corroded electrical connections",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty throttle position sensor or switch",
                "Check and repair any damaged wiring or connections",
                "Tighten or clean any loose or corroded electrical connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Reduced engine power or acceleration",
                "Illuminated check engine light",
                "Difficulty starting the engine",
                "Stalling or rough idling"
            ]
        },
        {
            "dtc": "P0505",
            "meaning": "Idle Control System Malfunction",
            "module": "Low voltage DC converter (LDC)",
            "status": "Current",
            "descriptions": [
                "The fault code P0505 indicates that there is an issue with the Idle Control System. This may cause the engine to perform poorly at an idle or stall altogether."
            ],
            "causes": [
                "Malfunctioning Idle Air Control (IAC) valve",
                "Dirty or clogged throttle body",
                "Vacuum leaks in the intake manifold or hoses",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the Idle Air Control (IAC) valve",
                "Clean or replace the throttle body",
                "Check and repair any vacuum leaks in the intake manifold or hoses",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Engine stalls or runs poorly at an idle",
                "Illuminated check engine light",
                "Fluctuating idle speed",
                "Rough idle or stalling when coming to a stop"
            ]
        },
        {
            "dtc": "P0500",
            "meaning": "Vehicle Speed Sensor Malfunction",
            "module": "Low voltage DC converter (LDC)",
            "status": "Current",
            "descriptions": [
                "The fault code P0500 indicates that there is an issue with the vehicle speed sensor. This may cause the speedometer to not work properly and can also cause issues with the transmission shifting."
            ],
            "causes": [
                "Faulty vehicle speed sensor",
                "Damaged or corroded wiring connections to the sensor",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty vehicle speed sensor",
                "Check and repair any damaged or corroded wiring connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Speedometer not working or giving incorrect readings",
                "Transmission shifting issues",
                "Illuminated check engine light"
            ]
        },
        {
            "dtc": "P0123",
            "meaning": "Throttle/Pedal Position Sensor/Switch A Circuit High Input",
            "module": "Tyre pressure monitoring system(TPMS)",
            "status": "Current",
            "descriptions": [
                "The fault code P0123 indicates that there is an issue with the circuit that controls the throttle position sensor or switch for pedal A. This may cause the engine to run poorly or not start at all."
            ],
            "causes": [
                "Faulty throttle position sensor or switch",
                "Short circuit in the wiring or connections",
                "Loose or corroded electrical connections",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty throttle position sensor or switch",
                "Check and repair any damaged wiring or connections",
                "Tighten or clean any loose or corroded electrical connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Reduced engine power or acceleration",
                "Illuminated check engine light",
                "Difficulty starting the engine",
                "Stalling or rough idling"
            ]
        },
        {
            "dtc": "P0505",
            "meaning": "Idle Control System Malfunction",
            "module": "Tyre pressure monitoring system(TPMS)",
            "status": "Current",
            "descriptions": [
                "The fault code P0505 indicates that there is an issue with the Idle Control System. This may cause the engine to perform poorly at an idle or stall altogether."
            ],
            "causes": [
                "Malfunctioning Idle Air Control (IAC) valve",
                "Dirty or clogged throttle body",
                "Vacuum leaks in the intake manifold or hoses",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the Idle Air Control (IAC) valve",
                "Clean or replace the throttle body",
                "Check and repair any vacuum leaks in the intake manifold or hoses",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Engine stalls or runs poorly at an idle",
                "Illuminated check engine light",
                "Fluctuating idle speed",
                "Rough idle or stalling when coming to a stop"
            ]
        },
        {
            "dtc": "P0500",
            "meaning": "Vehicle Speed Sensor Malfunction",
            "module": "Tyre pressure monitoring system(TPMS)",
            "status": "Current",
            "descriptions": [
                "The fault code P0500 indicates that there is an issue with the vehicle speed sensor. This may cause the speedometer to not work properly and can also cause issues with the transmission shifting."
            ],
            "causes": [
                "Faulty vehicle speed sensor",
                "Damaged or corroded wiring connections to the sensor",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty vehicle speed sensor",
                "Check and repair any damaged or corroded wiring connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Speedometer not working or giving incorrect readings",
                "Transmission shifting issues",
                "Illuminated check engine light"
            ]
        },
        {
            "dtc": "P0123",
            "meaning": "Throttle/Pedal Position Sensor/Switch A Circuit High Input",
            "module": "Immobilizer",
            "status": "Current",
            "descriptions": [
                "The fault code P0123 indicates that there is an issue with the circuit that controls the throttle position sensor or switch for pedal A. This may cause the engine to run poorly or not start at all."
            ],
            "causes": [
                "Faulty throttle position sensor or switch",
                "Short circuit in the wiring or connections",
                "Loose or corroded electrical connections",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty throttle position sensor or switch",
                "Check and repair any damaged wiring or connections",
                "Tighten or clean any loose or corroded electrical connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Reduced engine power or acceleration",
                "Illuminated check engine light",
                "Difficulty starting the engine",
                "Stalling or rough idling"
            ]
        },
        {
            "dtc": "P0123",
            "meaning": "Throttle/Pedal Position Sensor/Switch A Circuit High Input",
            "module": "HVAC",
            "status": "Current",
            "descriptions": [
                "The fault code P0123 indicates that there is an issue with the circuit that controls the throttle position sensor or switch for pedal A. This may cause the engine to run poorly or not start at all."
            ],
            "causes": [
                "Faulty throttle position sensor or switch",
                "Short circuit in the wiring or connections",
                "Loose or corroded electrical connections",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty throttle position sensor or switch",
                "Check and repair any damaged wiring or connections",
                "Tighten or clean any loose or corroded electrical connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Reduced engine power or acceleration",
                "Illuminated check engine light",
                "Difficulty starting the engine",
                "Stalling or rough idling"
            ]
        },
        {
            "dtc": "P0505",
            "meaning": "Idle Control System Malfunction",
            "module": "HVAC",
            "status": "Current",
            "descriptions": [
                "The fault code P0505 indicates that there is an issue with the Idle Control System. This may cause the engine to perform poorly at an idle or stall altogether."
            ],
            "causes": [
                "Malfunctioning Idle Air Control (IAC) valve",
                "Dirty or clogged throttle body",
                "Vacuum leaks in the intake manifold or hoses",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the Idle Air Control (IAC) valve",
                "Clean or replace the throttle body",
                "Check and repair any vacuum leaks in the intake manifold or hoses",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Engine stalls or runs poorly at an idle",
                "Illuminated check engine light",
                "Fluctuating idle speed",
                "Rough idle or stalling when coming to a stop"
            ]
        },
        {
            "dtc": "P0500",
            "meaning": "Vehicle Speed Sensor Malfunction",
            "module": "HVAC",
            "status": "Current",
            "descriptions": [
                "The fault code P0500 indicates that there is an issue with the vehicle speed sensor. This may cause the speedometer to not work properly and can also cause issues with the transmission shifting."
            ],
            "causes": [
                "Faulty vehicle speed sensor",
                "Damaged or corroded wiring connections to the sensor",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty vehicle speed sensor",
                "Check and repair any damaged or corroded wiring connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Speedometer not working or giving incorrect readings",
                "Transmission shifting issues",
                "Illuminated check engine light"
            ]
        },
        {
            "dtc": "P0123",
            "meaning": "Throttle/Pedal Position Sensor/Switch A Circuit High Input",
            "module": "Others",
            "status": "Current",
            "descriptions": [
                "The fault code P0123 indicates that there is an issue with the circuit that controls the throttle position sensor or switch for pedal A. This may cause the engine to run poorly or not start at all."
            ],
            "causes": [
                "Faulty throttle position sensor or switch",
                "Short circuit in the wiring or connections",
                "Loose or corroded electrical connections",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty throttle position sensor or switch",
                "Check and repair any damaged wiring or connections",
                "Tighten or clean any loose or corroded electrical connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Reduced engine power or acceleration",
                "Illuminated check engine light",
                "Difficulty starting the engine",
                "Stalling or rough idling"
            ]
        },
        {
            "dtc": "P0505",
            "meaning": "Idle Control System Malfunction",
            "module": "Others",
            "status": "Current",
            "descriptions": [
                "The fault code P0505 indicates that there is an issue with the Idle Control System. This may cause the engine to perform poorly at an idle or stall altogether."
            ],
            "causes": [
                "Malfunctioning Idle Air Control (IAC) valve",
                "Dirty or clogged throttle body",
                "Vacuum leaks in the intake manifold or hoses",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the Idle Air Control (IAC) valve",
                "Clean or replace the throttle body",
                "Check and repair any vacuum leaks in the intake manifold or hoses",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Engine stalls or runs poorly at an idle",
                "Illuminated check engine light",
                "Fluctuating idle speed",
                "Rough idle or stalling when coming to a stop"
            ]
        },
        {
            "dtc": "P0500",
            "meaning": "Vehicle Speed Sensor Malfunction",
            "module": "Others",
            "status": "Current",
            "descriptions": [
                "The fault code P0500 indicates that there is an issue with the vehicle speed sensor. This may cause the speedometer to not work properly and can also cause issues with the transmission shifting."
            ],
            "causes": [
                "Faulty vehicle speed sensor",
                "Damaged or corroded wiring connections to the sensor",
                "Failed engine control module (ECM)"
            ],
            "solutions": [
                "Replace the faulty vehicle speed sensor",
                "Check and repair any damaged or corroded wiring connections",
                "Replace the engine control module (ECM) if necessary"
            ],
            "symptoms": [
                "Speedometer not working or giving incorrect readings",
                "Transmission shifting issues",
                "Illuminated check engine light"
            ]
        }
    ],
    "battery_voltage": 12.5
}
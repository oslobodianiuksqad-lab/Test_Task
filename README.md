Oppizi Technical Assessment - Senior QA Engineer

Candidate: Oksana Stakhurska  
Target Role: Senior QA Engineer  

Deliverables in this Repository

Part 1: Integration Flow Diagrams

Detailed documentation is provided in Task1_Integration_Flow_Diagrams.docx with corresponding diagram images in the diagrams/ folder.

* Journey 1 (Campaign Creation): Models synchronous API orchestration across internal Data Services (validating serviceable geolocation areas, QR pool availability, and flyer stock levels) before persisting metadata to the Campaign Database with "Draft" status.
* Journey 2 (Agent Flyer Scan): Visualizes the mobile-to-backend lifecycle. Validating geofencing and logging deliveries are synchronous, while metrics dispatch to the Reporting Engine is decoupled asynchronously (fire-and-forget) to ensure zero UI latency for promoters on the street.
* Integration Points: Each boundary (J1-IP-1 to J2-IP-4) details contract expectations, status codes, timeout handling, and atomic rollback rules.


 Part 2: Open Charge Map API Tests

1. Open Charge Map API tests

Postman tests for two endpoints of the Open Charge Map API (https://api.openchargemap.io/v3):

- 'GET /poi/' (Ukraine, around lat 49.6587 / lon 25.7836, 50 km, max 100 results)
- 'GET /referencedata/'

2. What is in this repo

- 'Test_task_Part_2_API_testing.postman_collection.json' - the Postman collection with both requests and the test scripts
- 'README.md' - this file
- 'screenshots/' - screenshots of the test results in Postman
- 'reports/report.html' - Newman HTML report of a full run

3. How to set it up

1. Install Postman (desktop app or web version).
2. Click 'Import' and choose the collection file from this repo.
3. That's it. No variables or environment are needed, the full URLs are already in the requests.

The API key is sent in the 'x-api-key' header of each request. It is the key the public web map uses. If you want to use your own, open https://map.openchargemap.io/#/search, open the browser dev tools (Network tab), copy the key from any API call and paste it into the 'x-api-key' header of both requests.

4. How to run the tests

In Postman:

- For a single request, open it, press 'Send' and look at the 'Test Results' tab of the response.
- For everything at once, right-click the collection, choose 'Run collection' and press 'Run'.

From the command line (optional):
npm install -g newman
newman run Test_task_Part_2_API_testing.postman_collection.json

To also create an HTML report like the one in 'reports/':

npm install -g newman-reporter-htmlextra
newman run Test_task_Part_2_API_testing.postman_collection.json -r htmlextra --reporter-htmlextra-export reports/report.html

5. What the tests check

Poi tests (5 tests):

1. Status code is 200 and the response time is under 1000 ms.
2. The response is a non-empty array.
3. The first station has the expected schema: 'ID', 'UUID', 'AddressInfo', its first connection, 'StatusType', 'UsageType' and 'SubmissionStatus'.
4. All stations are in the country from the 'countrycode' request parameter (checked via 'AddressInfo.Country.ISOCode').
5. At least one connection has 'PowerKW' of 50 or more (a fast charger).

Referencedata tests (3 tests):

1. Status code is 200 and the response time is under 1000 ms.
2. Schema: all expected top-level properties are present, and the first charger type and the first country have the right fields and types.
3. Business logic: there are more than 50 countries, charger type 3 is fast-charge capable, status type 50 is "Operational" and the "CCS (Type 2)" connection type exists.

6. Test report

Run date: 29 November 2026. All tests passed.

- Poi tests: 5 of 5 passed. Response time was 650 ms in Postman and 363 ms in the Newman run.
- Referencedata tests: 3 of 3 passed. Response time was 397 ms in Postman and 227 ms in the Newman run.
- Full Newman run: 2 requests, 8 assertions, 0 failed, total run duration 797 ms, average response time 295 ms.

Screenshots of the Postman results are in 'screenshots/' ('Poi_tests_Screenshot_2026-11-29_142405.png' and 'Refdata_tests_Screenshot_2026-11-29_142506.png'). The full report is in 'reports/report.html', open it in a browser.

7. Notes

- The Poi results come from live data. The fast charger check can fail if there are no stations of 50 kW or more within 50 km of the chosen point.
- The schema checks look only at the first item of each list, not at every item.
- The country check relies on the 'Country.ISOCode' field in the response. The expected country is taken from the 'countrycode' parameter, so if you change the parameter, the check follows it.
- Response time depends on the network. On a slow connection the 1000 ms limit can fail.
- The API key is the one from the public web map. Don't publish a personal key in a public repository.



Part 3: Manual Testing & Test Documentation

Covers the Route Conflict Detection and Reassignment Auditing feature for the Oppizi Admin Dashboard.

Deliverables Breakdown: 

 1. Task3_Test cases.xlsx - Contains the core test artifacts organized into dedicated sheets:
    - Test cases: 14 scenarios covering functional flows, business rules (campaign in progress, route overlap, location type mismatch), RBAC permissions, and race conditions.
    - Test data table: Mapping of campaigns, routes, and agents for each test scenario.
    - Audit and Email verification: Detailed verification checkpoints for asynchronous audit logging and notification delivery.
    = Regression impact checklist: Modules potentially affected by route changes (e.g., active GPS tracking, reporting attribution, agent schedules). 

 2. Task3_Test_documentation.docx - Contains assumptions, risk analysis, and the formal bug report.
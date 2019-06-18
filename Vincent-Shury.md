# Vincent's Tasks

***

## ROUTES 
### HTML-ROUTE
 * DASHBOARD `"/"` **_Main React landing page_**

### API-ROUTES

 * CREATE RESERVATION
    * Create reservation `"/reserve/new"`
 * GET RESERVATION-TO-UPDATE
    * Update reservation `"/reserve/update/:id"`
 * PUT RESERVATION-TO-UPDATE
    * Update reservation `"/reserve/update/:id"`
 * GET ARRIVALS
    * view incoming arrivals `"/arrivals"`
 * GET IN-HOUSE-GUESTS/VISITORS
    * view in-house-guests `"/guests-in-house"`
 * GET BILLING DATA
    * Cashier accounting `"/billing"`

 * Reports `"/reports/"`
   * GET HOUSEKEEPING REPORT
      * `"/reports/house-keeping"`
   * GET DETAILED AVAILABILITY 
      * `"/reports/detailed-availability"`
   * GET HOUSE STATUS
      * `"/reports/house-status"`
***

* ## PASSPORT-USER-AUTHENTICATION/EXPRESS-SESSION
  * Set up [**Passport Authentication Middleware**](https://www.npmjs.com/package/passport) for user auth
  * TEST USER ACCOUNTS FOR AUTH

  * Set up [express-session](https://www.npmjs.com/package/express-session) for storing user sessions/preserving login state

***

* ## CONTROLLER
  * Create Custom ORM for MySQL Database queries
  * Export ORM for ROUTES
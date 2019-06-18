# Vincent's Tasks

***

## ROUTES 
### HTML-ROUTES
 * DASHBOARD `"/"` **_Main React landing page_**
   * view incoming arrivals `"/arrivals"`
   * view in-house-guests `"/guests-in-house"`
   * Cashier accounting `"/billing"`
   * Reports `"/reports/"`
     * `"/reports/house-keeping"`
     * `"/reports/detailed-availability"`
     * `"/reports/house-status"`
### API-ROUTES

 * CREATE RESERVATION
    * Create reservation `"/reserve/new"`
 * GET RESERVATION-TO-UPDATE
    * Update reservation `"/reserve/update/:id"`
 * PUT RESERVATION-TO-UPDATE
    * Update reservation `"/reserve/update/:id"`
 * GET ARRIVALS
 * GET IN-HOUSE-GUESTS/VISITORS
 * GET BILLING DATA
 * GET HOUSEKEEPING REPORT
 * GET DETAILED AVAILABILITY 
 * GET HOUSE STATUS

***

* ## PASSPORT-USER-AUTHENTICATION/EXPRESS-SESSION
  * Set up [**Passport Authentication Middleware**](https://www.npmjs.com/package/passport) for user auth
  * TEST USER ACCOUNTS FOR AUTH

  * Set up [express-session](https://www.npmjs.com/package/express-session) for storing user sessions/preserving login state

***

* ## CONTROLLER
  * Create Custom ORM for MySQL Database queries
  * Export ORM for ROUTES
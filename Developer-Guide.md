# Functional Requirements
## Web Frontend
1. Product list
2. Cart with products
3. Pay with Yape button
4. Confirmation/decline of pay
5. QR pop-up with instructions
## Web Backend
1. QR
* Creation: Receive order, identify seller
* Scanned detection
* Encryption
* Expiration
2. Database
* Planning
* Data access objects
* Indexing
* Postgres functions
3. Error handling
* Decline transaction manually in Yape app
* Phone shut down
* Bank non-responsive
* Blocked seller account
* QR scan failed
4. Data report
## App
1. App design
* Main screen with QR button
* Open camara
* "Do you want to confirm?" page
* Confirmation of payment
2. QR scanner
3. Order's total amount

# Non-Functional Requirements
1. QR code validation time
2. Response time of POST request
3. Bank server response
4. Programming language


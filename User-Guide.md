# Value Proposition
* Provide e-commerce owners with a free payment gateway.
* Speed up online shopping.
* Give customers an online payment option that is simple.
* Avoid having to fill the credit card's information.

# Target User Profile
**Name:** Carlo Mendoza

**Age:** 44

**Description:** An experienced businessman that has an e-commerce website that sells shoes.

**Motivations:** Reducing costs while also giving the customer the best shopping experience. He also cares about the speed of the transactions so that customers can checkout easier.

**Dislikes:** Long tedious processes, waiting in line, customers losing interest in buying his shoes and pineapple pizza.

# Product Survey
### Related Products:
* **[Mercado Libre:](https://www.mercadopago.com.pe/como-cobrar/codigo-qr?gclid=EAIaIQobChMI4cGt_oeI4gIVBEGGCh39bgLuEAAYASAAEgIIvfD_BwE)** Mercado Pago is Mercado Libre's payment gateway. One of its features is being able to generate a unique QR code for a business. A customer can then pay by scanning the QR in the Mercado Libre or Mercado Pago app and entering the amount they want to pay. While it does not charge any commission, it also does not support e-commerce transactions, making it different from YaPay.
* **[VisaNet:](https://www.visanet.com.pe/innovaciones/QR)** This uses the same method as Mercado Libre. The differences are that the customer pays in their preferred electronic wallet application such as Interbank's Wallie. It does charge the standard POS VisaNet commission.
### Survey:
More than 5 million Peruvians shop online, as said in a [study](https://elcomercio.pe/economia/mercados/5-millones-peruanos-compran-internet-noticia-537715) made by Interactive Advertising Bureau Peru. The survey made by the YaPay team has been answered by 192 people of whom 167 have shopped online at least once a year. 
84.4% of the respondents answered that they would use a QR code to pay their online shopping orders if offered the chance. We assume that it is linked to the fact that 78.9% of them found that manually typing their credit card information to pay online is tedious.
Out of the 192 people, 19 own an e-commerce business. 94.7% confirmed that they would use Yape as a free payment gateway and 68.4% would agree to promote Yape to their users.


[Link to survey](https://forms.gle/ea2ZSBsxpWh2ospu9)

# User Stories
### Must-Have:
1. As the Yape team I can collect analytics about the payments made with YaPay

2. [Epic] As an online shopper, I will know how to pay my order with Yape
- I will follow the instructions shown below the QR in the webpage that I’m buying from

3. As a online seller I can change my bank account associated with my Yape business profile.

4. [Epic] As an online shopper, I will not have to worry not being able to pay with YaPay because my transaction is in dollars 
- I will receive a warning about the exchange rate

5. As an online seller I can setup my payment gateway easily.

6. As an online seller, I can ensure the safety of my transactions behind a trustworthy platform(BCP).

7. [Epic]As an online shopper, I can make payments faster
-  don't have to carry my card around
- I have more time to keep shopping
- I can scan a QR code and pay without needing to type anything

8. [Epic] As an online shopper, I know my information is secure
- I don't have to put my card information in any webpage
- I can make sure I’m paying the right amount
- I get a confirmation of the transaction from both the webpage and the application

9. As the CEO, I can attract new customers by offering them a payment method that is faster and easier

10. [Epic] As a businessperson, I can lower my spendings
- I can have an option that will not charge me commissions for payment processing.
### Nice-To-Have:
1. As an online shopper, I can see the detailed order from the app, not just the final amount

2. As an online shopper, I can get a confirmation email from Yape.

3. As an online shopper, I can get a code instead of a QR in case my camera is malfunctioning

4. [Epic] As the CEO, I can attract more influential customers
- I can engage with new businesspeople to form beneficial collaborations

### Out of Scope:
1. As an online shopper, I can give donations to Yape 

2. As a businessperson, I can choose to share some of my income with Yape

3. As an online shopper, I can choose from which account I can pay with and which currency.

# Use Cases

## UC01
**System:** Online shopping platform

**User Case:** UC01 Buying online with Yape

**Actor:** Online shopper

**Preconditions:** Be logged-in in the Yape app

**MSS:**
1. Online shopper is in checkout page
2. Online shopping platform shows Yape as a payment method
3. Online shopper clicks on Yape
4. Online shopping platform shows a QR
5. Online shopper opens their Yape app to continue transaction (UC02)
6. Online shopping platform shows a confirmation in the payment method and continues with the next step

END USE CASE

**Extensions:**

5.1 Online shopper chooses to stop the transaction in Yape App

5.1.1 Online shopping platform shows a message of “Could not complete purchase” or “Purchase cancelled”

5.1.2. Return to step 2

## UC02
**System:** Yape App

**User Case:** UC02 Using the Yape app for online shopping confirmation

**Actor:** Online shopper

**Preconditions:** Online shopper paying online in a website that has Yape as a payment method

**MSS:**
1. Online shopper opens the Yape App
2. Online shopper opens the QR code scanner
3. Online shopper reads the QR code shown on the online selling platform with the QR scanner in their phone
4. Yape App shows a non-editable amount with the price of the item and name of the online selling platform
5. Yape App asks for a confirmation of the transaction
6. Online shopper confirms transaction
7. Yape app returns to main screen

END USE CASE

**Extensions:**

5.1 Online shopper chooses to stop the transaction

5.1.1. Jump to step 7

## UC03
**System:** Online shopping platform

**User Case:** UC03 Incorporate YaPay

**Actor:** Online seller

**Preconditions:** Have a Yape business account

**MSS:**
1. Online seller wants to incorporate YaPay
2. Online seller copies the YaPay script to their payment platform
3. Online seller links YaPay to their Yape account
4. The online shopping platform is now ready to use Yapay
5. Online seller promotes Yape to their clients

END USE CASE

## UC05
**System:** Online shopping platform

**User Case:** UC05 Collect information about the payments done with YaPay

**Actor:** Online shopper

**Preconditions:** Tracking code has been placed

**MSS:**
1. Online shopper decides to pay with Yape
2. Online shopper scans (UC01)
3. Frontend displays confirmation message
4. Backend sends report of transaction to the analytic service
5. Data is collected
6. Yape team process data for analytics

END USE CASE

# Glossary
* **Payment Gateway(Pasarela de pago):** A payment gateway is an e-commerce service that processes credit card payments for online and traditional brick and mortar stores.
* **Encryption:** The method by which plaintext or any other type of data is converted from a readable form to an encoded version that can only be decoded by another entity if they have access to a decryption key.
* **QR code:** QR, Quick Response, is a trademark for a type of matrix barcode that contains information about the item to which it is attached.
* **Checkout:** Part of the process of online shopping in which the customer enters delivery information and pays for the item.
* **Shopping cart:** Piece of e-commerce software on a web server that allows visitors to an Internet site to select items for eventual purchase.
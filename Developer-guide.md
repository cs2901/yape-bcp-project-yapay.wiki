# Introduction
YaPay aims to provide e-commerce owners with an easy-to-implement payment gateway without fees, based upon the Yape app by BCP. The gateway can be inserted into the seller's page and configured easily so that a Yapero can pay any order through Yape.

# Technology stack
* Backend -> Java with Spring Boot
* Frontend (Dummy e-commerce webpage & YaPay website) -> HTML with Bootstrap and ([IT](https://www.xfive.co/blog/itcss-scalable-maintainable-css-architecture/))CSS
* Dummy Yape App -> NativeScript with plain JS

# Code structure
## Backend
```
yapay_backend/
├── api
│   └── ObjectController.java
├── dao
│   ├── ObjectDataAccessService.java
│   └── ObjectDao.java
├── YaPay.java
├── model
│   └── Object.java
└── service
    └── SomeService.java
```
## Frontend (Dummy e-commerce webpage & YaPay website)
```
root
├── css
│   ├── components
│   ├── elements
│   ├── generic
│   ├── objects
│   ├── settings
│   ├── tools
│   └── trumps
├── img
├── index.html
└── js
    └── bootstrap.min.js
```

## Dummy Yape App
```
...
assets/
|-- app/
|-- |-- bootstrap.js
|-- |-- [application logic]
|-- internal/
|-- metadata/
|-- tns_modules/
|-- |-- application/
|-- |-- http/
|-- |-- [more modules]
...
libs/
|-- armeabi-v7a/
|-- |-- libNativeScript.so
|-- x86/
|-- |-- libNativeScript.so
|-- gson-2.2.4.jar
|-- nativescript.jar
|-- android-binding-generator.jar
|-- android-support-v4.jar
...
```
# Dummy e-commerce webpage
This webpage will contain a dummy e-commerce for testing purposes. It will have a basic product list and a payment page where the YaPay button will be located. 
# Dummy Yape App
This app is also for testing purposes. It will mock the real Yape app and the only functional section will be the QR scan button.
# YaPay website
This website will contain the script that, when copied into an e-commerce, provides the "Pay with Yape" functionality. The sellers must be able to easily copy the script and insert it into their webpages.
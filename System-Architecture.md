# Introduction to STOP 2.0

The main purpose of the STOP 2.0 is to allow the traveler to stop the desired bus in advance. The application uses GPS and small iBeacon Bluetooth transmitters for location. If the bus doesn't have the needed infrastructure, the application can be used as only a notifier when a person should get on/leave a bus.

This document is intended for people who want to get full picture of STOP 2.0 Architecture. Software is documented in the code and tests.

# Table of Contents
 - [1. Architecture diagram](#1. Architecture diagram)
 - [2. Backend](#Backend)
    - [2.1. Used technologies](#2.1. Used technologies)
    - [2.2. Database](#2.2. Database)
 - [3. Traveller Client](#Traveller Client)
 - [4. Driver Client](#Driver Client)

##1. Architecture diagram

<img src="https://docs.google.com/drawings/d/1QPv9s6xrtsgCB1ec4WtUeEO91kl1p74cR21Y2HFqdpM/pub?w=960&amp;h=720">

The arrows represent the transferred data and information flow.

##2. Backend

<img src="https://docs.google.com/drawings/d/1dDuQKtCeHXNPItUirn0dzZnAAalkGce-0d3k0KQcUjc/pub?w=960&amp;h=720">
The server component includes a Python Flask server providing REST application interface and PostgreSQL database. Both the web services and mock data are wrapped in individual Docker containers.

###2.1. Used Technologies
 - Python 3.5
 - Flask 
 - PostgreSQL
Full list of requirements can be found from [requirements.txt](https://github.com/STOP2/stop2.0-backend/blob/master/requirements.txt). 

###2.2. Database
####Tables
<img src="https://docs.google.com/drawings/d/1t3sFH_hoKAl8SAxDlfzHZqSotQXrpCo1dqhTFCB-E_4/pub?w=609&amp;h=501">
Currently there are no connections between tables. In the future when the user have to authenticate with Yle Tunnus, there should be "User" table and connection from there to Request table.

##3. Traveller Client

###3.1. Used technologies
 - React-native, Jest, Redux
<img src="https://docs.google.com/drawings/d/12PUXjPnSZEVqcleIY8juhqUC_O67eCFhwa0ilLeORMY/pub?w=708&amp;h=634">
The front end code follows the react-native design patterns, flow and Redux paradigm
###3.2. Structrure



		├── android					#android-spesific files
		│   ├── android.iml
		│   ├── app
		│   ├── build
		│   ├── build.gradle
		│   ├── gradle
		│   ├── gradle.properties
		│   ├── gradlew
		│   ├── gradlew.bat
		│   ├── keystores
		│   ├── local.properties
		│   └── settings.gradle
		├── app						#this is were most of the code is
		│   ├── actions
		│   ├── components
		│   ├── config
		│   ├── containers
		│   ├── pages
		│   ├── reducers
		│   ├── resources
		│   ├── store
		│   └── styles
		├── assets					#fonts
		│   ├── gotham-rounded-book.otf
		│   └── gotham-rounded-medium.otf
		├── config
		│   └── jest
		├── coverage					#test coverage
		│   ├── clover.xml
		│   ├── coverage-final.json
		│   ├── lcov.info
		│   └── lcov-report
		├── index.android.js
		├── index.ios.js
		├── ios						#ios-spesific files
		│   ├── Stop2TravellerClient
		│   ├── Stop2TravellerClientTests
		│   └── Stop2TravellerClient.xcodeproj
		├── LICENSE					#license (MIT)
		├── __mocks__
		│   ├── react-native-localization.js
		│   └── redux-mock-store.js
		├── node_modules
		│   ├── babel-eslint
		│   ├── babel-jest
		│   ├── babel-polyfill
		│   ├── babel-preset-react-native
		│   ├── base64-js
		│   ├── buffer
		│   ├── deep-diff
		│   ├── eslint
		│   ├── eslint-plugin-react
		│   ├── eslint-plugin-react-native
		│   ├── ieee754
		│   ├── isarray
		│   ├── jest
		│   ├── jest-react-native
		│   ├── react
		│   ├── react-native
		│   ├── react-native-android-permissions
		│   ├── react-native-awesome-button
		│   ├── react-native-beacons-android
		│   ├── react-native-bluetooth-serial
		│   ├── react-native-fcm
		│   ├── react-native-intent
		│   ├── react-native-localization
		│   ├── react-native-router-flux
		│   ├── react-native-slide-button
		│   ├── react-redux
		│   ├── react-test-renderer
		│   ├── redux
		│   ├── redux-logger
		│   ├── redux-mock-store
		│   ├── redux-thunk
		│   └── whatwg-fetch
		├── package.json				#dependencies and jest configs
		├── README.md
		└── secrets.tar.enc

## Driver Client

blaabaa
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
## Traveller Client
Currently there are no connections between tables. In the future when the user have to authenticate with Yle Tunnus, there should be "User" table and connection from there to Request table.

blaabaa

## Driver Client

blaabaa
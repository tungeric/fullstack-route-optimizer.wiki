# Overview
Scenario 1: you're taking a trip and you have a bunch of different destinations to go to. How do you figure out which locations to hit together?

Scenario 2: you're a delivery service and you have 20 packages to deliver to 20 different locations. How do you figure out what the most efficient route is to take?

That's what this app is intended for. Let's create something to allow people to add addresses to a list and figure out which would be the most efficient route to take to hit all of those addresses. Let's do this.

## Schema

First we'll need to iron down the structure of this application. Let's start with the most simple: addresses. These fields will more or less mirror what we get from the Google Maps API.

### Address
* street_number [string]
* route [string]
* locality [string]
* admin_area_level_2 [string]
* admin_area_level_1 [string]
* country [string] (not null)
* postal_code [string] (not null)
* formatted_address [string] (not null)
* lat [float] (not null)
* lng [float] (not null)

To organize our addresses, we'll need to put them into route "buckets", each of which will have a "base" address. Bases will correspond to a single address.

### Base
has_one :address
* name [string]
* address_id [integer] (not null)

### Route
has_one :base 
has_many :route_addresses
* name [string]
* base_id [integer]

We'll put the addresses into each route using an entity "route_addresses". Route addresses will know which route address is ahead or behind it but nothing else.

### Route_address
has_one :address
has_one :route
* route_id [integer] (not null)
* address_id [integer] (not null)
* prev_route_address_id [integer]
* next_route_address_id [integer]
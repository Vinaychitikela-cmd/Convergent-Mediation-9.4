The UDRs in PCF.Common contain general information about different time periods when rules associated with the periods should be active as well as routing information and any miscellaneous information.

Periods UDR
===========

The fields in the Periods are used for defining a period of time during which a rule is active or not active. If all the fields (except StartTime and StopTime) are left empty, the period will always be active.

**Field**

**Description**

`ID (int)`

The unique ID of the period.

`Name (string)`

The name of the period, e g used by the Rules UDR.

`StartTime (date)`

Defines the start date and time for this period. This is the overall start time for the period and this field is mandatory for all periods.

`StopTime (date)`

Defines the end date and time for this period. This is the overall end time for the period and this field is mandatory for all periods.

`StartTimeOfDay (date)`

Defines the start time of the day in hours and minutes for this period. The rules using this period will start being active at this time of day. The format should be HH:MM.

`StopTimeOfDay (date)`

Defines the end time of the day in hours and minutes for this period. The rules using this period will stop being active at this time of day. The format should be HH:MM.

`Weekdays (list <int>)`

Determines which weekdays the period should be active. The days are stated with integer values; 0 - Monday, 1 - Tuesday, 2 - Wednesday, 3 - Thursday, 4 - Friday, 5 - Saturday, and 6 - Sunday. Any combination is possible.

`IncludedPeriods (list <Period (PCF.Common)>)`

Contains a list of other periods that should be included in this period. Since the list contains periods, they can in turn include or exclude other periods in their respective `IncludedPeriods` and `ExcludedPeriods` settings, which can be useful for creating a more complex inclusion setup.

`ExcludedPeriods (list<Period (PCF.Common)>)`

Contains a list of other periods that should be excluded from this period. Since the list contains periods, they can in turn include or exclude other periods in their respective `IncludedPeriods` and `ExcludedPeriods` settings, which can be useful for creating a more complex exclusion setup.

Below is a screenshot of the **UDR Assistance** displaying the `Periods` UDR:

_Periods UDR_

Configuring a Period
--------------------

A period configuration can consist of either a single period or a period including or excluding one or several other periods.

To configure a period:

1.  Configure each period with **StartTime** and **StopTime** and any included/excluded periods.
    
2.  For periods that are not supposed to be active 24 h a day, 365 days a year, configure the fields **StartTimeOfDay** , **StopTimeOfDay** , and **Weekdays** .
    
    If no **Weekdays** are defined, the period will be active every day of the week.
    
    If no **StartTimeOfDay** or **StopTimeOfDay** are defined, the period will be active all the time that the included periods are active.
    
3.  Add periods that you want to include and exclude for the period in the **IncludedPeriods** and **ExcludedPeriods** fields.
    

note

**Note!**

If a period includes other periods, that should all be active during the same hours/minutes and days, you only have to configure the **StartTimeOfDay** , **StopTimeOfDay** , and **Weekday** fields in the top-level period.

However, if the included periods should be active during different hours/minutes or days, the **StartTimeOfDay** , **StopTimeOfDay** , and **Weekdays** fields should be configured for each included period and not for the top-level period.

**Note!**

If a period includes other periods, that should all be active during the same hours/minutes and days, you only have to configure the **StartTimeOfDay** , **StopTimeOfDay** , and **Weekday** fields in the top-level period.

However, if the included periods should be active during different hours/minutes or days, the **StartTimeOfDay** , **StopTimeOfDay** , and **Weekdays** fields should be configured for each included period and not for the top-level period.

Using the settings for including and excluding periods will create a tree structure with one period at the top with one or several periods included and excluded beneath. In order for a configured period to be active, all three of the following criteria must met:

*   The current timestamp must be within the set **StartTime** and **StopTime** of the top-level period.
    
*   If any periods are included, the current time stamp must be within the set **StartTimeOfDay** and **StopTimeOfDay** of at least one included period.
    
*   If any periods are excluded, the current time stamp cannot be within the **StartTimeOfDay** or **StopTimeOfDay** of any of the excluded periods.
    

Example of a Period Configuration
---------------------------------

In this example, we have a period including and excluding five other periods, configured as follows:

"Top Level" Period

StartTime

2012-01-01 08:00

StopTime

2015-12-31 08:00

Included periods

Weekdays, Weekends

Excluded periods

Midsummer

"Weekdays" Period

StartTime

2012-01-01 07:00

StopTime

2013-01-01 06:00

StartTimeOfDay

08:00

StopTimeOfDay

16:00

Weekdays

Monday(0), Tuesday(1), Wednesday(2), Thursday(3), Friday(4)

"Weekends" Period

StartTime

2012-01-01 07:00

StopTime

2013-01-01 06:00

StartTimeOfDay

08:00

StopTimeOfDay

16:00

Included periods

Ordinary, Christmas

"Midsummer" Period

StartTime

2012-06-22 12:00

StopTime

2012-06-23 00:00

StartTimeOfDay

12:00

StopTimeOfDay

16:00

Weekdays

Friday(4), Saturday(5)

"Christmas" Period

StartTime

2012-12-24 06:00

StopTime

2012-12-26 00:00

StartTimeOfDay

12:00

StopTimeOfDay

23:00

"Ordinary" Period

StartTime

2012-01-01 06:00

StopTime

2013-01-01 00:00

StartTimeOfDay

08:00

StopTimeOfDay

16:00

Weekdays

Saturday(5), Sunday(6)

_Example of a Period Configuration_  

If current date and time is **2012-06-08 10:00** (**a Friday**) the period will be active.

If current date and time is **2012-12-25 23:20** (a **Tuesday**) the period will not be active.

RouteToLocation UDR
===================

The `RouteToLocation` UDR defines a traffic route to the application's location.

**Field**

**Description**

`ID (int)`

The unique ID of the `RouteToLocation` UDR. This field is mandatory.

`dnai (string)`

This field contains the Data Network Access Identifier (DNAI), which identifies the location of the application. This field is mandatory.

`routeInfo (list <RouteToLocation (PCF.Common)>)`

Contains a list of `RouteInformation` UDRs which contain the traffic routing information, see the RouteInformation UDR section below.

`routeProfId (string)`

The routing profile ID.

A `RouteToLocation` UDR must include either a `routeInfo` list or a `routeProfId`.

Below is a screenshot of the **UDR Assistance** displaying the `RouteToLocation` UDR:

_RouteToLocation UDR_

RouteInformation UDR
====================

The RouteInformation UDR contains explicit routing information that can be used by the `RouteToLocation` UDR.

**Field**

**Description**

`ID (int)`

The unique ID of the `RouteInformation` UDR, used by the `RouteToLocation` UDR. This field is mandatory.

`Name (string)`

The name of the `RouteInformation` UDR. This field is mandatory.

`ipv4Addr (string)`

If IPv4 is used, this field specifies the IPv4 address to route to.

`ipv6Addr (string)`

If IPv6 is used, this field specifies the IPv6 address to route to.

`portNumber (int)`

The port number to route to. This field is mandatory.

A `RouteInformation` UDR must include either an `ipv4Addr` or an `ipv6Addr` address.

Below is a screenshot of the **UDR Assistance** displaying the `RouteInformation` UDR:

_RouteInformation UDR_
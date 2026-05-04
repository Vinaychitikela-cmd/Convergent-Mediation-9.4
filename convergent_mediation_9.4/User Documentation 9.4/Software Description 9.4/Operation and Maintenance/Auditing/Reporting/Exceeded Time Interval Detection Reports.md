MediationZone can be configured to deliver Audit Data generated reports when the time interval between two consecutive UDRs has exceeded the threshold specified by the customer.

This type of Audit is beneficial as it can:

*   Alert (by linking to alarms) network departments about disturbances
    
*   Provide traffic insight
    

Below is the table layout for time gap detection mechanism.

  

**Parameter**

**Type**

**Description**

ID

NUMBER

Type of technology

FILE\_NAME

VARCHAR

Name of processed file

PROCESSED\_DATE

DATE

SYSDATE

DELAY

NUMBER

Delay in seconds

TIME\_LIMIT

NUMBER

Limit in seconds

ANSWER\_TIME\_1

DATE

Answer time for the first UDR

ANSWER\_TIME\_2

DATE

Answer time for the second UDR

  

Below is a report tracking consecutive UDRs that have exceeded the time interval criteria for different call flows. This kind of reporting eases the detection of network and switch problems by showing the lack of activity during periods of time.  

      

**ID**

**FILE\_NAME**

**PROCESS\_DATE**

**DELAY**

**LIMIT**

**ANSWER\_TIME\_1**

**ANSWER\_TIME\_2**

01

U070416200595GCDR

17-04-07 05:59

31

10

16-04-2007 00:12:20

16-04-2007 00:12:51

01

U070416200595GCDR

17-04-07 05:59

20

10

16-04-2007 00:30:10

16-04-2007 00:30:30

01

U070416200595GCDR

17-04-07 05:59

12

10

16-04-2007 01:40:05

16-04-2007 01:40:17

02

U070416194294GCDR

17-04-07 05:56

35

30

16-04-2007 02:25:05

16-04-2007 02:25:22

02

U070416192093GCDR

17-04-07 05:53

42

30

16-04-2007 04:05:30

16-04-2007 04:05:35

01

U070416190092GCDR

17-04-07 05:50

20

10

16-04-2007 05:59:51

16-04-2007 06:00:10

01

U070416184291GCDR

17-04-07 05:47

22

10

16-04-2007 06:10:02

16-04-2007 06:10:25
Input/Output Data
=================

The Input/Output data is the type of data an agent expects and delivers.

The SAP CC REST agent utilises the two main UDRs below, based on the selected REST API service.

**REST API Service**

**Input UDR**

**Output UDR**

Charging service

SAPCCChargingRequest

SAPCCChargingRequest **OR** errorUDR

Loading service

SAPCCLoadingRequest

SAPCCLoadingRequest **OR** errorUDR

For further information, see SAP CC REST UDRs.

MIM
===

For information about the MIM and a list of the general MIM parameters, see Administration and Management in Legacy Desktop.

This agent does not publish or access any MIM parameters.
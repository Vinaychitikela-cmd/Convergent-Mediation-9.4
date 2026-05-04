If you want to reject certain messages when the load gets too heavy, you can use the Supervision Service. With this service, you can select one of the following overload protection strategies:

*   Radius\_AccessRequest - For rejecting requests of type AccessRequest
    
*   Radius\_AccountingIntermediate - For rejecting AccountingIntermediate requests
    
*   Radius\_AccountingStart - For rejecting AccountingStart requests
    
*   Radius\_AccountingStop - For rejecting AccountingStop requests
    

For each strategy, you can select if you want to reject 25, 50, or 100 % of the requests. See Workflow Properties for further information.
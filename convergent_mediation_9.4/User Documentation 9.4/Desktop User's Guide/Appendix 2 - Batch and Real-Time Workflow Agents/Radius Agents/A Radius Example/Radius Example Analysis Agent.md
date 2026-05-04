All decoding, validation, and manipulation are performed by the Analysis agent. The code logic is as follows:

1.  Each time the workflow is activated, a subscriber table is read into memory. To keep the example simple, the table content is assumed to be static. For a real implementation, it is recommended to re-read the table regularly.
    
2.  Decode the UDP packet. Consider only UDRs of the type _Default.extendedRadius.Access\_Request\_Int_.
    
3.  Perform a lookup against the subscriber table, and create a reply of the type _Default.extendedRadius.Access\_Accept\_Int_ or _Default.extendedRadius.Access\_Reject\_Int_, depending on whether the subscriber was found in the table.
    
4.  Route the reply back to the Radius agent.
    

text reqList = listCreate(drudr); radius.Radius r = (radius.Radius) input; string err = udrDecode("Radius.Request\_Dec", reqList, r.requestMessage, true); if ( (err != null) || (listSize(reqList) != 1) ) { debug("Decoding error: " + err); return; } drudr elem = (drudr) listGet(reqList, 0); if (instanceOf(elem, Default.extendedRadius.Access\_Request\_Int)) { Default.extendedRadius.Access\_Request\_Int req = (Default.extendedRadius.Access\_Request\_Int) elem; table rowFound = tableLookup( tmp\_tab, "SUBSCRIBER", "=", req.User\_Name ); if (tableRowCount(rowFound) > 0) { Default.extendedRadius.Access\_Accept\_Int resp = udrCreate(Default.extendedRadius.Access\_Accept\_Int); resp.Identifier = req.Identifier; r.responseMessage = udrEncode("Default.extendedRadius.Response\_Enc", resp); udrRoute( r ); } else { Default.extendedRadius.Access\_Reject\_Int resp = udrCreate(Default.extendedRadius.Access\_Reject\_Int); resp.Identifier = req.Identifier; r.responseMessage = udrEncode("Default.extendedRadius.Response\_Enc", resp); udrRoute( r, "Response" ); } } else { debug("Invalid request type"); } } \]\]>
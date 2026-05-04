Each Radius UDR will be packed containing both the request and response UDRs for each case, along side the general NAS information, such as port and IP address.

Included with the Radius bundle is a general `Radius` format, containing all possible record types valid for Radius. The Radius agent will use this format for recognising the type of data. The actual decoding of the contents (`requestMessage`), and the encoding of the reply (`responseMessage`) must be handled through a user defined format.

note

**Note!**

Never change or reuse Radius output UDR from the Radius server.

**Note!**

Never change or reuse Radius output UDR from the Radius server.

**Setting**

**Description**

`attributeType (int)`

If the `packetType` is either ACCOUNTINT\_REQUEST, DISCONNECT\_REQUEST, or CHANGE\_OF\_AUTHORIZATION\_REQUEST, this field will contain the value of the Acct-Status-Type attribute, otherwise it will have the value 0.

`context (any)`

This field stores information about the context in which the operation has been invoked.

`hashKey (string)`

Provided that duplicate checking is enabled, and CRC32 is selected as method, this field will contain the calculated check sum for the packet. For all other cases it will be set to `NULL`.

`packetType (int)`

This field indicates the type of Radius request, ACCESS\_REQUEST, ACCOUNTING\_REQUEST, DISCONNECT\_REQUEST, or CHANGE\_OF\_AUTHORIZATION\_REQUEST.

`remoteIP (ipaddress)`

The IP address of the NAS.

`remotePort (int)`

The port used for communication with the NAS.

`requestMessage (bytearray)`

This field contains a request UDR. Depending on the settings on the NAS, it can be any of the following packet types:

ACCESS\_REQUEST  
ACCOUNTING\_REQUEST  
DISCONNECT\_REQUEST  
CHANGE\_OF\_AUTHORIZATION\_REQUEST 

In terms of authentication, CHAP is supported. PAP, MSCHAP and EAP are not fully supported. To use these protocols, you must configure the APL code as required. See the example below, APL code to configure authentication using CHAP.

For details on these standards, see RFC 2865 ([http://www.ietf.org/rfc/rfc2865.txt](http://www.ietf.org/rfc/rfc2865.txt)), RFC 2866 ([http://www.ietf.org/rfc/rfc2866.txt](http://www.ietf.org/rfc/rfc2866.txt)) and RFC 5176 ([http://www.ietf.org/rfc/rfc5176.txt](http://www.ietf.org/rfc/rfc5176.txt)).

An Ultra Format Definition must be designed to handle decoding of this field.

`responseMessage (bytearray)`

The field containing a response UDR. Depending on the settings on the NAS, it can be any of the following packet types:

ACCESS\_ACCEPT  
ACCESS\_REJECT  
ACCOUNTING\_RESPONSE  
DISCONNECT\_ACK  
DISCONNECT\_NAK  
CHANGE\_OF\_AUTHORIZATION\_ACK  
CHANGE\_OF\_AUTHORIZATION\_NAK 

In terms of authentication, CHAP is supported. PAP, MSCHAP and EAP are not fully supported. To use these protocols, you must configure the APL code as required. See the example below, APL code to configure authentication using CHAP.

For details on these standards, see RFC 2865 ([http://www.ietf.org/rfc/rfc2865.txt](http://www.ietf.org/rfc/rfc2865.txt)), RFC 2866 ([http://www.ietf.org/rfc/rfc2866.txt](http://www.ietf.org/rfc/rfc2866.txt)) and RFC 5176 ([http://www.ietf.org/rfc/rfc5176.txt](http://www.ietf.org/rfc/rfc5176.txt)).

An Ultra Format Definition must be designed to handle decoding of this field.

`sourceIP (ipaddress)`

The source IP address.

`sourcePort (int)`

The source port.

`statusMessage (string)`

The status message field is set to communicate status while a message is being sent or received.

`throttled (boolean)`

This flag indicates whether the UDR has been throttled or not. Default is `false`, and if the UDR has been throttled, it will be set to `yes`. 

**Example - APL code to configure authentication using CHAP**

text UDRlist = listCreate(drudr); if (r.requestMessage == null) { debug("Error???!!"); return; } result = udrDecode( "Request\_Dec", // Decoder Name UDRlist, r.requestMessage, true); if (null != result) { debug("udrDecode FAILED: "+result); return; } int i; int antObjects = listSize(UDRlist); drudr aReq; while (i < antObjects) { aReq = listGet(UDRlist, i); if (instanceOf(aReq, Accounting\_Request\_Int)) { // debug("Accounting Request from: "+r.remoteIP+":"+r.remotePort); Accounting\_Request\_Int req = (Accounting\_Request\_Int)aReq; Accounting\_Response\_Int resp = udrCreate(Accounting\_Response\_Int); resp.Code = 5; resp.Identifier = req.Identifier; resp.Authenticator = req.Authenticator; resp.NAS\_Port = req.Identifier; r.responseMessage = udrEncode("Response\_Enc", resp); debug("Accounting Request: "+req.Identifier); udrRoute(r, "Responses"); } else if (instanceOf(aReq, Access\_Request\_Int)) { boolean shouldReject = false; string s\_passwd = "hemligt"; // Lookup based on User-Name bytearray b\_passwd; strToBA (b\_passwd, s\_passwd); debug("Access Request from: "+r.remoteIP+":"+r.remotePort); Access\_Request\_Int req = (Access\_Request\_Int)aReq; Access\_Accept\_Int resp = udrCreate(Access\_Accept\_Int); Access\_Reject\_Int rej = udrCreate(Access\_Reject\_Int); rej.Code = 3; rej.Identifier = req.Identifier; rej.Authenticator = req.Authenticator; resp.Code = 2; resp.Identifier = req.Identifier; resp.Authenticator = req.Authenticator; resp.Login\_TCP\_Port = 6789; // Dummy for my tests ONLY resp.NAS\_Port = req.Identifier; // Dummy for my tests ONLY if (udrIsPresent(req.CHAP\_Password)) { if (udrIsPresent(req.CHAP\_Challenge)) { // debug("CHAP Challenge based: "+req.CHAP\_Challenge); if (!isValidCHAP\_Passwd(req.CHAP\_Iden,req.CHAP\_Password, b\_passwd, req.CHAP\_Challenge)) { list msg = listCreate(string, "CHAP failure: CHAP\_Challenge based."); shouldReject = true; rej.Reply\_Message = msg; } } else { string auth = baToStr(req.Authenticator); // debug("Authenticator based: "+auth); if (!isValidCHAP\_Passwd(req.CHAP\_Iden,req.CHAP\_Password, b\_passwd, req.Authenticator)) { list msg = listCreate(string, "CHAP failure: Authenticator based."); shouldReject = true; rej.Reply\_Message = msg; } } if (udrIsPresent(req.User\_Password)) { list msg = listCreate(string, "Protocol ERROR: Both User\_Password and CHAP\_Password is present."); shouldReject = true; rej.Reply\_Message = msg; } } else if (udrIsPresent(req.User\_Password)) { // debug("User\_Password: "+req.User\_Password); if ( (! strStartsWith(req.User\_Password, s\_passwd)) || (strLength(s\_passwd) != strLength(req.User\_Password))) { list msg = listCreate(string, "Invalid user name/password."); shouldReject = true; rej.Reply\_Message = msg; } } else { list msg = listCreate(string, "STATE NOT SUPPORTED YET!"); shouldReject = true; rej.Reply\_Message = msg; } if (shouldReject) { r.responseMessage = udrEncode("Response\_Enc", rej); } else { r.responseMessage = udrEncode("Response\_Enc", resp); } debug(r.responseMessage); udrRoute(r, "Responses"); } else { debug("\*\*\* Invalid radius request from "+r.remoteIP+":"+r.remotePort+" \*\*\*"); } i = i + 1; } }\]\]>
The example in this section describes how to decode and encode XML data.

The example includes the following:

*   Workflow and Ultra configurations ([ultra\_xml\_example.zip](https://infozone.atlassian.net/wiki/download/attachments/352185461/ultra_xml_example.zip?version=1&modificationDate=1728837395675&cacheVersion=1&api=v2)):
    
    *   `CSV_TO_XML_WF` - Collects a CSV-formatted file and converts it to XML. Optional fields that are not included in the CSV are populated in the workflow.
        
    *   `XML_TO_CSV_WF` - Collects an XML-formatted file and converts it to CSV. Optional fields in the XML are discarded.
        
    *   `ULTRA_CSV` - CSV decoder and encoder.
        
    *   `ULTRA_XML` - XML decoder and encoder.
        
*   Input data in CSV format ([INFILE01.txt](https://infozone.atlassian.net/wiki/download/attachments/352185461/INFILE01.txt?version=1&modificationDate=1728837393717&cacheVersion=1&api=v2)).
    

Follow these steps to run the example:

1.  Download the example files to `/opt/ultraXML`.
    
2.  Create the subdirectory `indata` in `/opt/ultraXML`.
    
3.  Copy `INFILE01.txt` to `/opt/ultraXML/indata`.
    
4.  Open the System Importer and select `/opt/ultraXML/ultra_xml_example.zip`. Import all configurations.
    
5.  Start the workflow `CSV_TO_XML_WF`. This creates an XML file based on the CSV input in the directory `/opt/ultraXML/out`.
    
6.  Copy the generated XML file to the directory `/opt/UltraXML/indata`.
    
7.  Start the workflow `XML_TO_CSV_WF`. A CSV file that is identical to the downloaded input file is created in `/opt/ultraXML/out`.
    

Below is a description of the Ultra configuration that is used for XML encoding and decoding.

**Example - ULTRA\_XML**

To decode or encode XML data, a format definition (an XML Schema syntax) is included in Ultra `xml_schema` block.

text };\]\]>

Collected XML UDRs are often terminated by one or several whitespace characters. When mapping, the whitespace temporary record is identified. Although input data that includes trailing whitespace characters is valid in XML, it is recommended that you eliminate them when decoding the data. To remove any excessive white spaces from the XML UDRs, the external format `WhiteSpace` is used with the `in_map` of the decoder. For further information, see In-maps and Decoders.

text

The internal and external formats can be mapped automatically, but are mapped explicitly in the example. This is to demonstrate how the interpretation of XML types works.

text Transactions; };   internal Transaction { string TxId; string User; string IP; string Item; long Value; date Timestamp; string Currency; list Misc; }; in\_map inTransactionLog: external(TRANSACTION\_LOG), internal(TransactionLog) { i:Transactions and e:TRANSACTION using in\_map inTransaction; }; in\_map inTransaction: external(TRANSACTION), internal(Transaction) { i:TxId and e:TXID; i:User and e:USER; i:IP and e:IP; i:Item and e:ITEM; i:Value and e:VALUE; i:Timestamp and e:TIMESTAMP; i:Currency and e:CURRENCY; i:Misc and e:MISC; }; out\_map outTransactionLog: external(TRANSACTION\_LOG), internal(TransactionLog) { i:Transactions and e:TRANSACTION using out\_map outTransaction; }; out\_map outTransaction: external(TRANSACTION), internal(Transaction) { i:TxId and e:TXID; i:User and e:USER; i:IP and e:IP; i:Item and e:ITEM; i:Value and e:VALUE; i:Timestamp and e:TIMESTAMP; i:Currency and e:CURRENCY; i:Misc and e:MISC; }; \]\]>

To get rid of white spaces, create a <literal>in\_map</literal> for the external format  `WhiteSpace` using the `discard_output` option. For further information, see the In-maps. 

text

To remove as many white spaces as possible from the processed data, WS\_map is set first in the decoder.

text
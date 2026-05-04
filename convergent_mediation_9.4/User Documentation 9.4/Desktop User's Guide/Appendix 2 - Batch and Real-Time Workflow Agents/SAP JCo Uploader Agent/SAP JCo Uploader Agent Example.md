This section provides an example of a workflow and ultra format definitions for the Decoder and Analysis agents to illustrate how the SAP JCo uploader agent can be used. 

_Example workflow with SAP JCo Uploader agent_

Decoder Agent **agent ultra format definition**
-----------------------------------------------

This is a simple decoder, decoding by `0xA` (line feed) since the file format is flexible.

Analysis Agent **ultra format definition**
------------------------------------------

Click to expand getListOfBitField(HeaderUDR header, string data) { list result = listCreate(BitFieldUDR); if (data != null) { //All fields are comma seperated list fields = strSplit(data, ","); if (listSize(fields) > 3) { header.version = listGet(fields,0); header.rfcName = listGet(fields,1); int i = 2; //In this example, every bitFieldUDR has the format "FieldName:FieldType" while (i < listSize(fields)) { BitFieldUDR bitField = udrCreate(BitFieldUDR); string value = listGet(fields,i); list nameAndType = strSplit(value, ":"); if (listSize(nameAndType) >= 2) { bitField.fieldName = listGet(nameAndType, 0); bitField.fieldType = listGet(nameAndType, 1); } else { bitField.fieldName = value; } listAdd(result, bitField); i = i + 1; } //Add the entire bitFieldUDR list into HeaderUDR header.listOfBitFields = result; } else { abort ("Header has less than 3 fields!"); } } return result; }\]\]>
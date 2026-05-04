The functions described in this section are used to decode binary encoded Avro messages.

The following functions for AVRO Decoding/Encoding described here are:

1

avroInitialize
==============

This function initialises a schema registry provider that is used to obtain schemas used in _avroDeserialize_ and _avroSerialize_ functions

**Parameter**

**Description**

`schemaRegistry`

The binary encoded Avro message to decode

schemaField

A DynamicAvro UDR 

Returns

  

avroDeserialize
===============

This function decodes a binary encoded Avro message to a DynamicAvro UDR 

**Parameter**

**Description**

avroDecoderUDR

AvroDecoderUDR containing a bytearray with a binary encoded Avro message to decode

Returns

A DynamicAvro UDR containing decoded message 

note

**Note!**

avroDeserialize function has to be used inside try-catch block if the exception handling is required

**Note!**

avroDeserialize function has to be used inside try-catch block if the exception handling is required

**Example - Decoding AVRO Binary Encoded Message**

avroSerialize
=============

This function encodes a schema defined structure using binary Avro encoder

note

**Note!**

avroSerialize function has to be used inside try-catch block if the exception handling is required

**Note!**

avroSerialize function has to be used inside try-catch block if the exception handling is required

**Parameter**

**Description**

avroEncoderUDR

AvroEncoderUDR containing data to encode and specifying selected schemaID (data must match selected schema)

Returns

binary encoded Avro message

**Example - Encoding UDR to AVRO**

 APL:

text fieldz = mapCreate(string,any); // name Avro.AvroRecordUDR name = udrCreate(Avro.AvroRecordUDR); map namefields = mapCreate(string,any); mapSet(namefields, "firstName", ""); mapSet(namefields, "lastName", "Kula"); name.fullname = "example.avro.FullName2"; name.fields = namefields; mapSet(fieldz, "name", name); // favorite number mapSet(fieldz, "favorite\_number", (int)1632); // colour mapSet(fieldz, "favorite\_color", "Green"); // football team (spelled with one "o" in schema) Avro.AvroEnumUDR favorite\_fotball\_team = udrCreate(Avro.AvroEnumUDR); favorite\_fotball\_team.fullname = "example.avro.teams.teams"; favorite\_fotball\_team.symbol = "Djurgarden"; mapSet(fieldz, "favorite\_fotball\_team", favorite\_fotball\_team); // IP address list ipAddresslist = listCreate(any); Avro.AvroFixedUDR ipv4Address = udrCreate(Avro.AvroFixedUDR); ipv4Address.fullname = "example.avro.ipv4Address"; ipv4Address.bytes = baCreateFromHexString("00ABCDEF"); listAdd(ipAddresslist, ipv4Address); Avro.AvroFixedUDR ipv6Address = udrCreate(Avro.AvroFixedUDR); ipv6Address.fullname = "example.avro.ipv6Address"; ipv6Address.bytes = baCreateFromHexString("00ABCDEFEFEFEFEFEFEFEFEFEFEFEFEF"); listAdd(ipAddresslist, ipv6Address); mapSet(fieldz, "ipAddresses", ipAddresslist); // favoriteFoodList Avro.AvroRecordUDR favoriteFoodList = udrCreate(Avro.AvroRecordUDR); Avro.AvroRecordUDR dish1 = udrCreate(Avro.AvroRecordUDR); Avro.AvroRecordUDR dish2 = udrCreate(Avro.AvroRecordUDR); Avro.AvroRecordUDR dish3 = udrCreate(Avro.AvroRecordUDR); map dish3Map = mapCreate(string,any); mapSet(dish3Map, "dish", "Brown beans"); mapSet(dish3Map, "next", null); dish3.fields = dish3Map; dish3.fullname = "example.avro.favoriteFood"; map dish2Map = mapCreate(string,any); mapSet(dish2Map, "dish", "Pannkakor"); mapSet(dish2Map, "next", dish3); dish2.fields = dish2Map; dish2.fullname = "example.avro.favoriteFood"; map dish1Map = mapCreate(string,any); mapSet(dish1Map, "dish", "Ramen"); mapSet(dish1Map, "next", dish2); dish1.fields = dish1Map; dish1.fullname = "example.avro.favoriteFood"; favoriteFoodList.fullname = "example.avro.favoriteFood"; favoriteFoodList.fields = dish1Map; mapSet(fieldz, "favoriteFoodList", favoriteFoodList); // salary mapSet(fieldz, "salary", 347857486343); // myFixed Avro.AvroFixedUDR myFixed = udrCreate(Avro.AvroFixedUDR); bytearray myFixed\_bytes = baCreateFromHexString("DEADBEEF"); myFixed.bytes = myFixed\_bytes; myFixed.fullname = "example.avro.myfixed"; mapSet(fieldz, "myFixed", myFixed); // myFloat mapSet(fieldz, "myFloat", (float)0.4); // myDouble mapSet(fieldz, "myDouble", (double)0.5); // RootUsers map rootUsers = mapCreate(string,any); Avro.AvroRecordUDR olleBack = udrCreate(Avro.AvroRecordUDR); olleBack.fullname = "example.avro.RootUsers"; map fields1 = mapCreate(string,any); mapSet(fields1, "rootUser", "Allan"); mapSet(fields1, "privileges", (int)3); olleBack.fields = fields1; Avro.AvroRecordUDR nisseHult = udrCreate(Avro.AvroRecordUDR); nisseHult.fullname = "example.avro.RootUsers"; map fields2 = mapCreate(string,any); mapSet(fields2, "rootUser", "Guran"); mapSet(fields2, "privileges", (int)2); nisseHult.fields = fields2; mapSet(rootUsers, "olleBack", olleBack); mapSet(rootUsers, "nisseHult", nisseHult); mapSet(fieldz, "rootUsers", rootUsers); // array\_of\_maps list array\_of\_maps = listCreate(any); map map1 = mapCreate(string,any); Avro.AvroRecordUDR Nyckel = udrCreate(Avro.AvroRecordUDR); map nyckelFields = mapCreate(string,any); mapSet(nyckelFields,"favoriteUser", "Sture D.Y."); mapSet(nyckelFields,"favoriteNumber", (int)10); Nyckel.fullname = "example.avro.some\_record"; Nyckel.fields = nyckelFields; mapSet(map1, "Nyckel", Nyckel); listAdd(array\_of\_maps, map1); map map2 = mapCreate(string,any); Avro.AvroRecordUDR Nyckel2 = udrCreate(Avro.AvroRecordUDR); map nyckel2Fields = mapCreate(string,any); mapSet(nyckel2Fields,"favoriteUser", "Sture D.A."); mapSet(nyckel2Fields,"favoriteNumber", (int)12); Nyckel2.fullname = "example.avro.some\_record"; Nyckel2.fields = nyckel2Fields; mapSet(map2, "Nyckel2", Nyckel2); listAdd(array\_of\_maps, map2); mapSet(fieldz, "array\_of\_maps", array\_of\_maps); // debug("--------------- fields ------------------"); // debug(fieldz); // debug("--------------- fields ------------------"); record.fields = fieldz; debug("-------------- record -------------------"); debug(record); debug("-------------- record -------------------"); return record; }\]\]>
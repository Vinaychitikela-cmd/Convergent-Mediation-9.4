decoder example

This example shows how to configure an Avro Decoder/Encoder to be used with a schema registry, providing an Avro schema.

To read more about UDRs. refer to Avro Decoder Types and UDRs.

Example configuration:

The configuration includes a workflow simulating a schema register that returns schemas to simplify the setup. See the workflow configuration for the schema content.

Disk\_1
-------

This agent collects files containing one complete binary encoded Avro message.  
This example assumes that each file contains one Avro message.

You can use the following file as input for the Disk\_1 agent:

Analysis\_1
-----------

This agent is responsible for creating an AvroDecoderUDR and filling in the necessary information that are required for Avro Decoder:

APL code:

Decoder\_1
----------

This is an example of how you can configure an Avro Decoder and a schema register.

Analysis\_2
-----------

This agent shows an example of how one can read a decoded Avro message and create an `AvroEncoder` UDR that is an input for the Avro encoder.

Reading decoded Avro message is done by inspecting DynamicAvro UDR _data_ field. The type of it depends on an Avro schema used for decoding. This examples shows how to access elements of different types.

Preparing data for encoding is done by populating `AvroEncoder` UDR.

APL code:

fields = (map)inp.fields; debug("MyDouble value: " +mapGet(fields, "myDouble")); //debug(mapGet(fields, "rootUsers")); //Get an enum debug(mapGet(fields,"favorite\_fotball\_team")); //Print the whole list debug(mapGet(fields, "favoriteFoodList")); //Get the first list element debug(mapGet(fields, "favoriteFoodList").fields.dish); //Preview the second list element debug(mapGet(fields, "favoriteFoodList").fields.next); //Preview the third list element debug(mapGet(fields, "favoriteFoodList").fields.next.fields.next); //Get the fourth element - null means no more elements debug(mapGet(fields, "favoriteFoodList").fields.next.fields.next.fields.next); //Get a record included in a record AvroRecordUDR nameRecord = (AvroRecordUDR)mapGet(fields, "name"); //Get a value of one of the fields of the included record debug(mapGet(nameRecord.fields, "lastName")); //Get a list of maps, print first element list arrayOfMaps = (list)(mapGet(fields, "array\_of\_maps")); debug(listGet(arrayOfMaps,0)); //Part 2 - Preparing input for encoding //Record as a top element of the schema Avro.AvroRecordUDR record = udrCreate(Avro.AvroRecordUDR); record.fullname = "example.avro.User3"; //Map to keep record's fields map fieldz = mapCreate(string,any); // name Avro.AvroRecordUDR name = udrCreate(Avro.AvroRecordUDR); map namefields = mapCreate(string,any); mapSet(namefields, "firstName", ""); mapSet(namefields, "lastName", "Kula"); name.fullname = "example.avro.FullName2"; name.fields = namefields; mapSet(fieldz, "name", name); // favorite number mapSet(fieldz, "favorite\_number", (int)1632); // colour mapSet(fieldz, "favorite\_color", "Green"); // football team (spelled with one "o" in schema) Avro.AvroEnumUDR favorite\_fotball\_team = udrCreate(Avro.AvroEnumUDR); favorite\_fotball\_team.fullname = "example.avro.teams.teams"; favorite\_fotball\_team.symbol = "Djurgarden"; mapSet(fieldz, "favorite\_fotball\_team", favorite\_fotball\_team); // IP address list ipAddresslist = listCreate(any); Avro.AvroFixedUDR ipv4Address = udrCreate(Avro.AvroFixedUDR); ipv4Address.fullname = "example.avro.ipv4Address"; ipv4Address.bytes = baCreateFromHexString("00ABCDEF"); listAdd(ipAddresslist, ipv4Address); Avro.AvroFixedUDR ipv6Address = udrCreate(Avro.AvroFixedUDR); ipv6Address.fullname = "example.avro.ipv6Address"; ipv6Address.bytes = baCreateFromHexString("00ABCDEFEFEFEFEFEFEFEFEFEFEFEFEF"); listAdd(ipAddresslist, ipv6Address); mapSet(fieldz, "ipAddresses", ipAddresslist); // favoriteFoodList Avro.AvroRecordUDR favoriteFoodList = udrCreate(Avro.AvroRecordUDR); Avro.AvroRecordUDR dish1 = udrCreate(Avro.AvroRecordUDR); Avro.AvroRecordUDR dish2 = udrCreate(Avro.AvroRecordUDR); Avro.AvroRecordUDR dish3 = udrCreate(Avro.AvroRecordUDR); map dish3Map = mapCreate(string,any); mapSet(dish3Map, "dish", "Brown beans"); mapSet(dish3Map, "next", null); dish3.fields = dish3Map; dish3.fullname = "example.avro.favoriteFood"; map dish2Map = mapCreate(string,any); mapSet(dish2Map, "dish", "Pannkakor"); mapSet(dish2Map, "next", dish3); dish2.fields = dish2Map; dish2.fullname = "example.avro.favoriteFood"; map dish1Map = mapCreate(string,any); mapSet(dish1Map, "dish", "Ramen"); mapSet(dish1Map, "next", dish2); dish1.fields = dish1Map; dish1.fullname = "example.avro.favoriteFood"; favoriteFoodList.fullname = "example.avro.favoriteFood"; favoriteFoodList.fields = dish1Map; mapSet(fieldz, "favoriteFoodList", favoriteFoodList); // salary mapSet(fieldz, "salary", 347857486343); // myFixed Avro.AvroFixedUDR myFixed = udrCreate(Avro.AvroFixedUDR); bytearray myFixed\_bytes = baCreateFromHexString("DEADBEEF"); myFixed.bytes = myFixed\_bytes; myFixed.fullname = "example.avro.myfixed"; mapSet(fieldz, "myFixed", myFixed); // myFloat mapSet(fieldz, "myFloat", (float)0.4); // myDouble mapSet(fieldz, "myDouble", (double)0.5); // RootUsers map rootUsers = mapCreate(string,any); Avro.AvroRecordUDR olleBack = udrCreate(Avro.AvroRecordUDR); olleBack.fullname = "example.avro.RootUsers"; map fields1 = mapCreate(string,any); mapSet(fields1, "rootUser", "Allan"); mapSet(fields1, "privileges", (int)3); olleBack.fields = fields1; Avro.AvroRecordUDR nisseHult = udrCreate(Avro.AvroRecordUDR); nisseHult.fullname = "example.avro.RootUsers"; map fields2 = mapCreate(string,any); mapSet(fields2, "rootUser", "Guran"); mapSet(fields2, "privileges", (int)2); nisseHult.fields = fields2; mapSet(rootUsers, "olleBack", olleBack); mapSet(rootUsers, "nisseHult", nisseHult); mapSet(fieldz, "rootUsers", rootUsers); // array\_of\_maps list array\_of\_maps = listCreate(any); map map1 = mapCreate(string,any); Avro.AvroRecordUDR Nyckel = udrCreate(Avro.AvroRecordUDR); map nyckelFields = mapCreate(string,any); mapSet(nyckelFields,"favoriteUser", "Sture D.Y."); mapSet(nyckelFields,"favoriteNumber", (int)10); Nyckel.fullname = "example.avro.some\_record"; Nyckel.fields = nyckelFields; mapSet(map1, "Nyckel", Nyckel); listAdd(array\_of\_maps, map1); map map2 = mapCreate(string,any); Avro.AvroRecordUDR Nyckel2 = udrCreate(Avro.AvroRecordUDR); map nyckel2Fields = mapCreate(string,any); mapSet(nyckel2Fields,"favoriteUser", "Sture D.A."); mapSet(nyckel2Fields,"favoriteNumber", (int)12); Nyckel2.fullname = "example.avro.some\_record"; Nyckel2.fields = nyckel2Fields; mapSet(map2, "Nyckel2", Nyckel2); listAdd(array\_of\_maps, map2); mapSet(fieldz, "array\_of\_maps", array\_of\_maps); record.fields = fieldz; debug("-------------- record -------------------"); debug(record); debug("-------------- record -------------------"); Avro.AvroEncoderUDR encode = udrCreate(Avro.AvroEncoderUDR); encode.data = record; encode.writerSchemaID = "7"; //debug(encode); udrRoute(encode); } }\]\]>

Encoder\_1
----------

This is an example of how you can configure an Avro Encoder and a schema register to be used:
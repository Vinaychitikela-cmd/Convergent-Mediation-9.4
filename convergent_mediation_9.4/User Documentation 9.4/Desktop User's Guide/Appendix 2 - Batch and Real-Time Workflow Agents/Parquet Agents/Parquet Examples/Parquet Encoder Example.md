This example illustrates typical use of the Parquet Encoder agent in a batch workflow. The following configurations will be created:

*   An Ultra Format
    
*   A Parquet Profile
    
*   A Batch Workflow that makes use of the Parquet Encoder agent to create Parquet documents
    

Define an Ultra Format
----------------------

A simple Ultra Format needs to be created for the incoming UDRs. For more information about the Ultra Format Editor and the UFDL syntax, refer to the Ultra Reference Guide.  

**Example - Ultra**

Create an Ultra Format as defined below:

text

Define a Parquet Profile
------------------------

The Parquet Profile is used to define the Schema as well as define advanced properties for encoding. See Parquet Profile Configuration Schema for information on how to open the Parquet Profile editor.

Profile - Schema Tab
--------------------

_Profile Configuration Example - Schema Tab_

The Schema Tab contains a single dialog box to specify the Parquet Schema.

**Example - Parquet Schema**

The structured text block shows an example Parquet schema for a book asset. Copy and paste this text to your schema.

text

Profile - Advanced Tab
----------------------

_Profile Configuration Example - Advanced Tab_

The Advanced Tab includes a number of dialogs with default values retained.

Create a Batch Workflow
-----------------------

In this workflow, CSV records in a disk are retrieved that are then encoded into a Parquet document. The workflow is illustrated here:

_Example workflow with Parquet Encoder_

Walking through the example workflow from left to right, we have:

*   A Disk agent that reads in the source file as a byte array.
    
*   A Decoder agent that parses the bytes from the file and decodes the CSV records, passing BookRecord UDRs to the Analysis agent.
    
*   An Analysis agent that transforms these incoming BookRecord UDRs into ParquetEncoderUDRs in accordance with the schema specified in the Parquet Profile.
    
*   The Parquet Encoder agent that receives the ParquetEncoderUDRs, encodes the data with Parquet, and forwards the data as a byte-array.
    
*   The Disk Collection forwarding agent receives the byte-array data and writes out a Parquet document.
    

This section walks through the steps of creating such a batch workflow.

Disk
----

Disk-Input is a Disk Collection agent that collects data from an input file and forwards it to the Decoder agent.

Double-click on the Disk-Input agent to display the configuration dialog for the agent:

_Example of a Disk agent configuration_

Decoder
-------

The Decoder agent receives the input data from the Disk agent, translates it into UDRs and forwards them to the Analysis agent. Double-click on the Decoder agent to display the configuration dialog.

_Example of an Decoder agent configuration_

In this dialog, choose the Decoder that you defined in your Ultra Format.

Analysis
--------

The Analysis Agent transforms the data from each BookDecoder UDR into a ParquetEncoderUDR. In particular, the ParquetEncoderUDR includes a map with contents that mirror the Parquet schema defined in the profile.

Double-click on the Analysis agent to display the configuration dialog.

_The Analysis agent dialogue with the APL code defined._

In this dialog, the APL code for handling input data is written. In the example, each BookRecord UDR is transformed into a ParquetEncoderUDR. Adapt the code according to your requirements.

You can also see the UDR type used in the UDR Types field, in this example it is a `BookRecord`.

**Example - Parquet APL**

The APL code below shows an example of constructing a ParquetEncoderUDR:

text payload = mapCreate(string,any); mapSet(payload, "requiredInt32Field", record.requiredInt32Field); mapSet(payload, "requiredInt64Field", record.requiredInt64Field); mapSet(payload, "requiredDoubleField", record.requiredDoubleField); mapSet(payload, "requiredStringField", record.requiredStringField); mapSet(payload, "optionalStringField", record.optionalStringField); mapSet(payload, "missingOptionalStringField", record.missingOptionalStringField); mapSet(payload, "optionalTimestampMillisField", record.optionalTimestampMillisField); // // encode // ParquetEncoderUDR encoderUDR = udrCreate(ParquetEncoderUDR); encoderUDR.payload = payload; // // route // udrRoute(encoderUDR); } } } \]\]>

Note in the code that the data in the payload map in the ParquetEncoderUDR mirrors the schema configured in the profile. Non-matching structures will result in errors at runtime.

Parquet Encoder
---------------

The Parquet Encoder agent creates a Parquet document based on the ParquetEncoderUDRs it receives from upstream agents.

Double-click on the Parquet Encoder agent to display the configuration dialog.

_The Parquet Encoder agent with the Parquet Profile defined._

In this dialog, choose the Parquet Profile that you defined earlier.

Disk Forwarder
--------------

Disk-Output is a Disk Forwarding agent that writes bytes to an output file on disk.

Double-click on the Disk-Output agent to display the configuration dialog for the agent:

_Example of a Disk agent configuration_

Running the Workflow
--------------------

When you run the Workflow, it processes the CSV file from the input directory and writes out a corresponding Parquet file in the configured output directory.
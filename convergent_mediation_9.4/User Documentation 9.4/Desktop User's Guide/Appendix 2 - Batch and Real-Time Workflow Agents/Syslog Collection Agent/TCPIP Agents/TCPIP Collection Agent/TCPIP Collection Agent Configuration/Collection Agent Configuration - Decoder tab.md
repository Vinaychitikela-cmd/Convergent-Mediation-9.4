The Decoder tab contains settings related to the decoding of the collected data. These settings change depending on the decoder selected.

_Decoder configuration options_

Decoder Tab Settings
--------------------

**Decoder Type**

**Setting**

**Description**

Ultra Format Editor Decoder

Decoder

Click **Browse** to select a decoder created in the Ultra Format Editor.

Full Decode

(Optional) Select to fully decode the UDR before it is sent out from the decoder agent. This may impact performance, but ensures all decoding errors are detected.

If not selected (default), "lazy" decoding is used. This means that the actual decoding work may be done later in the workflow, when the field values are accessed for the first time. Corrupt data (data for which decoding fails) may not be detected during the decoding stage, but can cause a workflow to abort later in the process.

MZ Tagged Format

Decoder

Click **Browse** to select the built-in MZ Tagged Format decoder.

Tagged UDR Type

Click **Add** to select from available internal UDR formats to reprocess and send out. The decoder auto-detects if the compressed format is used.

JSON Format

Decoder

Click **Browse** to select the built-in JSON Format decoder.

UDR Type

Click **Browse** to select the UDR type to send out. Choose a predefined UDR or `DynamicJson` UDR (allows a field of type `any` for payload).

Unmapped Fields

If using `DynamicJson` or a UDR with an `any` or `map` field, select where to put unmapped fields. If set to (None), unmapped fields are lost.

Schema Path

Enter the path to the JSON schema to use.

CSV Format

Decoder

Click **Browse** to select the built-in CSV Format decoder.

UDR Type

Click **Browse** to select the UDR type to send out. Choose a predefined UDR or `DynamicCsv` UDR if the format is unknown.

Format

Select the CSV format: Unix, Mac, Windows, Excel, or Custom. If Custom is selected, the following additional settings appear.

Delimiter

(Custom only) Enter the delimiter character(s) for CSV fields.

Use Quote

(Custom only) Select if quotes are used in the CSV.

Quote

(Custom only) If **Use Quote** is selected, enter the type of quotes used.

Line Break

(Custom only) Enter how line breaks are expressed in the CSV.
To open the configuration dialog, click the **New Configuration** button and select **WS Profile** from the **Configurations** dialog.

note

**Note!**

Any restrictions on the WSDL format will be ignored by the outgoing web service.

**Note!**

Any restrictions on the WSDL format will be ignored by the outgoing web service.

The Web Service Profile consists of four tabs: **Configuration,** **Security, Advanced,** and **View WSDL Configuration.**

_WS profile configuration_

The Configuration tab consists of two main parts: **WSDL Configuration** and **WSDL Validation**.

note

**Note!**  
If you are using Legacy Desktop, the WSDL Configuration will look different. You will see separate options for importing single and concatenated WSDL files.

**Note!**  
If you are using Legacy Desktop, the WSDL Configuration will look different. You will see separate options for importing single and concatenated WSDL files.

  
The WS profile configuration can handle a single WSDL file or several at once. Use the **Import** button to open the **Import New File** dialog.

_Import New File dialog_

Here you can browse for and import a selected WSDL file via the web browser. If present, they are imported at the same time as the WSDL file. If not, a validation error occurs.

Basic validation of the WSDL file is performed before the file is imported. After the file is imported, the content of the WSDL file and adherent files can be viewed in the View WSDL Content tab.

A more extended validation of the WSDL file is performed when the profile is saved.

You can use the **Export** button to export the original WSDL file to a ZIP file.

When you select an entry, you are presented with an actions list allowing you to further interact with it:

_WS Profile Actions List_

**Action**

**Description**

Clear Selection(s)

Clears the currently selected item(s).

View

Opens the **WSDL Schema** screen, where you can view the schema of the selected entry.

_WSDL Schema screen_

Replace

Opens the **Replace Existing File** screen, where you can replace the contents of the selected entry by uploading the desired files.

_Replace Existing File Screen_

Delete

Deletes the selected entry.

Underneath the entries selection table, you can select a **Service Port Definition** from the dropdown list, if several such definitions are available.

You can also select if it is a **Policy-Based WSDL**. When **Policy Based** is checked, it means that all security should be added as policies in the WSDL file. Security Profiles, Username, and Passwords still need to be entered in the Security tab, depending on the specific security actions required by the policy.

The **WSL Validation** section allows you to select one or more validation checks if desired.

**Validation Type**

**Description**

Enable Desktop WSDL Validation

Select to enable a desktop-side validation of the provided WSDL files.

Enable Platform-Side Schema Validation

Select to enable a platform-side validation of the provided WSDL files.
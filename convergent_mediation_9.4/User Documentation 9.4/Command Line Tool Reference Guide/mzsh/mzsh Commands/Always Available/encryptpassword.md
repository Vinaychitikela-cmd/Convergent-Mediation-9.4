**Usage**

text\] | \[-a|-alias \[ | -e \]\]\]\]\]>

Encrypts a password and prints out the result. Use this command to create an encryption of a password.

When you run encryptpassword in non-interactive mode, special shell characters must be escaped or the password may become truncated. You can use backslash (\\) to escape a special character.

**Example - Escaping special character**

You can escape all special characters in a string by surrounding it with single quotes (').

**Example - Escaping all characters in a string**

'\]\]>

If single quote characters are part of the password, these can be escaped with backslash (\\).

**Example - Escaping single quote characters**

The input to encryptpassword can be done in interactive mode where the password is hidden from terminal history.

**Example - Encrypt password in interactive mode**

**Hint!**

 You can use the encrypted password as a password value in an external reference or in a password cell of a workflow table.

Options
-------

The command accepts the following options:

**Option**

**Description**

`[<password>]`

The password you want to encrypt.

`[-a|-alias]`

Use this option to encrypt a password with an alias.

note

**Note!**  
In order to use this option, an alias must have been generated with the Java keytool.

**Note!**  
In order to use this option, an alias must have been generated with the Java keytool.

When this option is not used, the system default key will be used.If you want to use this option, the path and password to the keystore has to be indicated by setting the Platform properties `mz.cryptoservice.keystore.path` and `mz.cryptoservice.keystore.password`. The keystore must also contain keys for all the aliases you want to use. For further information about these properties, see [https://infozone.atlassian.net/wiki/x/cGn8F](https://infozone.atlassian.net/wiki/x/cGn8F) in the [https://infozone.atlassian.net/wiki/x/A2b9F](https://infozone.atlassian.net/wiki/x/A2b9F).

`[-e]`

Use this option to encrypt a password with another alias.

note

**Note!**  
The Platform has to be started, and you have to log in to be able to use the `-a` and `-e` options.

**Note!**  
The Platform has to be started, and you have to log in to be able to use the `-a` and `-e` options.

Return Codes
------------

Listed below are the different return codes for the `encryptpassword` command:

**Code**

**Description**

0

Will be returned if the command was successful.

1

Will be returned if the argument count is incorrect.

3

Will be returned if the encryption went wrong.
# Person Lookup

Person Lookup is a Windows desktop utility for finding people in an LDAP directory. Enter a name, email address, employee identifier, or work phone number to view contact details, organizational information, office location, and group memberships. When several people match, you can browse their records and copy individual values to the clipboard.

**Version 3.0** · January 1, 2020 · Written by Greg Webb

> [!IMPORTANT]
> **Use this application as an example to adapt for your own LDAP environment.** The original implementation was written for GM’s GPLDv2 directory. Its connection settings, identifiers, and internal links are specific to that environment.

## Requirements

- Windows with HTML Applications (`.hta`) and VBScript enabled.
- ActiveX Data Objects (ADO) and the ADSI OLE DB provider (`ADsDSOObject`).
- Authorized access to your LDAP directory and permission to read the attributes you plan to display.

## Adapt the application to your directory

Save [Person-Lookup.hta](./Person-Lookup.hta) and [Person-Lookup.ico](./Person-Lookup.ico) in the same folder. Open the HTA in a text editor before running it. The file contains both the HTML interface and the VBScript that queries the directory.

| Where to look | What to change |
| --- | --- |
| `lstHost` and `ProcessLookup` | Replace the example environments, server addresses, and search base (`strLDAPDN`) with your directory settings. |
| `g_cnLDAP` in `ProcessLookup` | Replace the embedded bind settings with your organization’s approved authentication method. |
| `lstSearchField` and `ProcessLookup` | Map the search options to your attributes. Adjust the identifier lengths in **Auto Detect** and the rule that excludes deleted entries. |
| `strAttributes` and `ParseRecordset` | Update the requested attributes and corresponding HTML fields together. The script builds field IDs by prefixing attribute names with `txt`. |
| `FilterGroups` | Adjust the group membership field and filters to match your naming conventions. |
| `OpenProfile`, `OpenOrg`, and `OpenAccessAdmin` | Replace the original internal links or remove the buttons if your organization has no equivalent services. |

> [!WARNING]
> The original code reads credentials from the environment options in the HTA. Before sharing your copy, remove any credentials from both active and commented-out settings. Keep passwords out of source control.

Test your changes with a known record. Check the displayed values against your directory, then try a search that returns multiple matches.

## Look up a person

1. Double-click **Person-Lookup.hta** and select your configured **Environment**.
2. Choose a **Search Field** or leave **Auto Detect** selected.
3. Enter a value in **Search For** and press **Enter** or click **Lookup Person**.
4. If several records match, use **First**, **Prev**, **Next**, and **Last** to browse them. The counter shows your position in the results.
5. Use **Group Filter** to narrow the displayed memberships for the current person. Choose **All Groups** to restore the full list.

By default, the original query excludes entries marked `entryStatus=deleted`. **Include Deleted Users** removes that exclusion.

## Search examples

These fictional examples illustrate the original search rules. Substitute values from your own directory.

| Search field | Enter | What it looks for |
| --- | --- | --- |
| Auto Detect | `alex.morgan@example.com` | Email address (`mail`) |
| Full Name | `Alex Morgan` | Common name (`cn`) |
| Last Name | `Morg*` | Surnames beginning with “Morg” (`sn`) |
| First Name and Last Name | `Alex` &#124; `Morgan` | Given name and surname together (`givenName` and `sn`) |
| GMID | `am1234` | User ID (`uid`) |
| GMIN | `123456789` | GM unique identifier (`gmUniqueIdentifier`) |
| Phone Numbers | `555-0100` | Work phone (`telephoneNumber`) |

Use an asterisk (`*`) as a wildcard. For a two-part name search, type a vertical bar between the names, as in `Alex | Morgan`. Leave one side blank to match any value on that side.

### How Auto Detect works

The original application checks for an `@` first, then a space. Those indicate an email address and a full name, respectively. Otherwise, it treats nine characters as a GMIN, six as a GMID, and everything else as a full name.

For example, `Morgan` has six characters, so **Auto Detect** interprets it as a GMID. Select **Last Name** to search for the surname instead.

## Copy a value

| Action on a populated field | Clipboard result |
| --- | --- |
| Click | Original capitalization |
| **Ctrl** + click | Lowercase |
| **Alt** + click | Uppercase |

## Notes on the original guide

The [original PDF guide](./Person-Lookup.pdf) illustrates the GPLDv2 interface. Two details differ from the supplied version 3.0 source.

- **Lowercase copying** uses **Ctrl** + click. The PDF lists **Shift** + click.
- **Phone Numbers** searches `telephoneNumber` only. The results display both work and mobile numbers, although the menu and guide suggest both are searchable.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The application does not open | Confirm that your Windows environment permits HTA and VBScript execution. |
| A lookup fails to connect | Check the selected environment, network access, search base, and authentication settings. |
| A known person does not appear | Select the search field explicitly and verify that the status filter matches your directory’s schema. |
| A field is blank | Check the attribute name, its corresponding HTML field ID, and whether the account can read that value. |

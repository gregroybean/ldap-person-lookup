# Person Lookup

Person Lookup is a Windows application that searches the GPLD directory over LDAP. Find people by name, ID, email address, or phone number, then view their directory details and group memberships.

## Requirements

- Microsoft Windows
- Access to the LDAP network

## Installation

1. Create a folder on your local drive.
2. Download `Person-Lookup.hta` and `Person-Lookup.ico` into the same folder.
3. Double-click `Person-Lookup.hta` to launch the application.

## Look up a person

1. Under **Environment**, keep **GPLDv2 Production** (the default) or select **GPLDv2 Pre-Production**.
2. Leave **Search Field** set to **Auto Detect** or choose a specific field.
3. In **Search For**, enter a GMID, GMIN, internet email address, phone number, mobile number, or name. You can use wildcards.
4. Click **Lookup Person** or press **Enter**.

For name searches, enter a full name, a last name, or a first and last name separated by a vertical bar, such as `Alex | Morgan`.

If several records match, Person Lookup displays the first one. Use **First**, **Prev**, **Next**, and **Last** to browse the results.

## Filter results

- **Include Deleted Users** expands the default search from `active` and `futurehire` users to include `deleted` users.
- **Group Filter** limits the group memberships displayed for a person. For example, select **Socrates** or **Enterprise Groups** to show only that group type.

## Copy a field value

Hover over a field to see which attribute will be copied.

| Action | Clipboard contents |
| --- | --- |
| Click | Value as displayed |
| Shift + click | Value in lowercase |
| Alt + click | Value in uppercase |

## Support

For questions, contact [greg.webb@greg.roy.bean.com](mailto:greg.webb@greg.roy.bean.com).

_Based on the Person Lookup guide revised January 1, 2020._

![keymanagement diagram](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/blob/development/API/database/keymanagement_diagram.png)

The MySQL database contains 6 entities:

**propertytype**(property_type_id, property_type)

**property**(property_id, property_name, property_type_id, property_address, property_city, property_state, property_zip, property_country)

**keyholdertype**(keyholder_type_id, keyholder_type)

**keyholder**(keyholder_id, first_name, last_name, email, phone, keyholder_type_id)

**keybundlestatus**(keybundle_status_id, keybundle_status)

**keybundle**(keybundle_id, keybundle_status_id, property_id, keyholder_id, keybundle_checkout_date, keybundle_due_date

***

**keybundle** references property_id, on deleting property_id the deletion will not cascade down to lessen the chance of user error and possible disastrous data loss.

**keybundle_id** is the only attribute that is not automatically generated.
***

**property_name**, **keybundle_checkout_date** and **keybundle_due_date** may contain null values.

***

**keybundle** has default value: default keyholder is keyholder_id=1 (the owner of the company in mock data). This sets initial keyholder to be the key manager to ease data entry.

***

To create database, connect to AWS via MySQL workbench with credentials that allow database creation (DevOps sets this up) and run the [db creation script](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/blob/feature-sprint1-anuslorah/API/database/keymanagement_db_create_script.sql). This creates all necessary tables.

***

To ease the process of development you can run a [script to populate](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/blob/feature-sprint1-anuslorah/API/database/keymanagement_db_mock_data.sql) the database with a small amount of mock data.
![keymanagement diagram](https://raw.githubusercontent.com/North-Seattle-College/ad440-winter2020-thursday-repo/feature-sprint1-anuslorah/API/database/keymanagement_diagram.png)

Database contains 6 entities:

**propertytype**(property_type_id, property_type)

**property**(property_id, property_name, property_type_id, property_address, property_city, property_state, property_zip, property_country)

**keyholdertype**(keyholder_type_id, keyholder_type)

**keyholder**(keyholder_id, first_name, last_name, email, phone, keyholder_type_id)

**keybundlestatus**(keybundle_status_id, keybundle_status)

**keybundle**(keybundle_id, keybundle_status_id, property_id, keyholder_id, keybundle_chechout_date, keybundle_due_date

***

**keybundle** references property_id, on deleting property_id the deletion will not cascade down to lessen the chance of user error and possible disastrous data loss.

***

**keybundle** has default value: 
* default keyholder is is keyholder_id=1 (that would be the owner in mock data) 

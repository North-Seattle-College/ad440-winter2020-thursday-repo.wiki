![keymanagement diagram](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/blob/sprint1-databasecreation-anuslorah/API/database/keymanagement_diagram.png)

Database contains 4 entities:

**property**(property_id, property_name, property_type, property_address, property_city, property_state, property_zip,
property_country) 

**keyholder**(keyholder_id, first_name, last_name, email, phone, user_type)

**keybundle**(keybundle_id, keybundle_status, property_id, keyholder_id, keybundle_chechout_date, keybundle_due_date)

**mykey**(key_id, key_type, key_status, property_id, keyholder_id, keybundle_id, key_chechout_date, key_due_date)

***

**keybundle** references property_id, on deleting property_id the deletion will not cascade down to lessen the chance of user error and possible disastrous data loss.

***

Both **keybundle** and **mykey** have default values: 
* default keyholder is is keyholder_id=1 (that would be the owner in mock data) 
* default status="checked in".
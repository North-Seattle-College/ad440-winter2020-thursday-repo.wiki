### Swagger API documentation
https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4

### In:
GET https://url... .../dev/keybundle/{keyid}

### Out:
200: keybundle retreived


`{
    "keybundle_id": 101,
    "keybundle_status_id": 1,
    "property_id": 1,
    "keyholder_id": 1,
    "keybundle_checkout_date": null,
    "keybundle_due_date": null
}`


400: malformed request (keybundle_id is not a positive integer)


404: keybundle not found (keybundle_id does not exist in DB)

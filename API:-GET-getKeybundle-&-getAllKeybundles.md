### Swagger API documentation
https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4

### In:

for all keybundles:

GET https://api.2edusite.com/feature-sprint5/keybundle?limit=4&skip=1

* limit: number of keybundles to get
* skip: number of keybundles to skip over starting from earliest

for a specific keybundle id:

GET https://api.2edusite.com/feature-sprint5/keybundle/{keybundle_id}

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

or

`[
    {
        "keybundle_id": 101,
        "keybundle_status_id": 1,
        "property_id": 1,
        "keyholder_id": 1,
        "keybundle_checkout_date": null,
        "keybundle_due_date": null
    },
    {
        "keybundle_id": 102,
        "keybundle_status_id": 1,
        "property_id": 1,
        "keyholder_id": 1,
        "keybundle_checkout_date": null,
        "keybundle_due_date": null
    },
    {
        "keybundle_id": 103,
        "keybundle_status_id": 1,
        "property_id": 2,
        "keyholder_id": 1,
        "keybundle_checkout_date": null,
        "keybundle_due_date": null
    },
    {
        "keybundle_id": 104,
        "keybundle_status_id": 1,
        "property_id": 3,
        "keyholder_id": 1,
        "keybundle_checkout_date": null,
        "keybundle_due_date": null
    }
]`

400: malformed request (keybundle_id is not a positive integer)


404: keybundle not found (keybundle_id does not exist in DB)

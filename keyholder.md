### #POST	                           

## ## /user	
In: 
* json with keyholder info
* {
  "first_name": "fg",
  "last_name": "desta",
  "email": "206@.com",
  "phone": 206123456,
  "keybundle_type": "Manager"
} 
***    
Out:
* 200: key holder created(ok)
* 500: internal server error
* 400: not found additional info required			




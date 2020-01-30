### #POST	                           

## ## /user	
In: 
* json with keyholder info
* example
 `{`
  `"first_name": "xxx",`
  `"last_name": "xxx",`
  `"email": "xxx",`
  `"phone": 111,`
  `"keybundle_type": "xxx"`
`}``
***    
Out:
* 200: key holder created(ok)
* 500: internal server error
* 400: not found additional info required			




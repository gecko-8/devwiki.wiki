[Up](https://github.com/gecko-8/devwiki/wiki/Other-Tools)

# Password

## Alpha-numeric, 8-30 length  
```/^[a-zA-Z0-9]{8,30}$/```  

## At least 1 uppercase letter, at least 1 lowercase letter, at least on number, at least 1 special character, 8-32 length  
```/^(?=.*[0-9])(?=.*[a-z])(?=.*[A-Z])(?=.*[*.!@$%^&(){}[]:;<>,.?/~_+-=|\]).{8,32}$/```
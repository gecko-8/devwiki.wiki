[Up](https://github.com/gecko-8/devwiki/wiki/Symfony)

1. Pull out the data  
```$result = $jsonResponse->GetContent();```  
1. Decode the json  
```$decodedResult = json_decode($result);```  
1. Do what you need to do with the data
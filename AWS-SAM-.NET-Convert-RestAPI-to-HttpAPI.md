[Up](https://github.com/gecko-8/devwiki/wiki/AWS-SAM)  

1. Open LambdaEntryPoint.cs
1. Change class LambdaEntryPoint inherits from to Amazon.Lambda.AspNetCoreServer.APIGatewayHttpApiV2ProxyFunction
1. Open serverless.template
1. In Events section(s), change all "Api" types to "HttpApi"
1. Under Outputs, change "ServerlessRestApi" to "ServerlessHttpApi"
1. Remove "Prod/" from "Fn::Sub" value
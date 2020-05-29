# Introduction

BinckBank OpenAPI is a Restful API Platform to access BinckBank's trading services. Below you will find answers to commonly asked questions from our users. If you can't find the answer to your question below please contact us at openapi@binck.nl.

***

##  FAQ

_Q: Are ETF products and quotes covered by Binck OpenApi?_\
A: All instruments available on the Binck website are available in the API. 

_Q: Are there lists available for leveraged products such as ETF's and Turbo's?_\
A: Using the GET /instruments search endpoint you can easily find different types of instrument types such as trackers, for example:\
`curl "https://api.binck.com/api/v1/instruments?searchText=IE00B3XXRP09&accountNumber=743399293&includeTickSizes=true&range=0-0&instrumentType=tracker" -H "Accept: application/json; charset=utf-8" -H "Accept-Language: en-US,en;q=0.5" --compressed -H "Content-Type: application/json; charset=utf-8" -H "Authorization: Bearer YOUR-BEARER-TOKEN" -H "Origin: http://localhost" -H "DNT: 1" -H "Connection: keep-alive"`

_Q: The bearer token lasts one hour, is it possible to extend this client side with a refresh token?_\
A: The bearer token lasts for one hour, but can be refreshed using a refresh token. This can be done 23 times. Sessions can last for 24 hours if kept active. A request at least every 15 minutes would be necessary in this case.

_Q: Can I send the authorization params in the URL for getting a token_?\
A: While this action will get you a token, it will return an unauthorized error when it's used because the token was retrieved with the client data exposed. The params need to be send in the request body according to the 0Auth2 flow.

_Q: Is there a client library for Java?\
A: Yes, see the [ASP.NET Core SignalR Java client](https://docs.microsoft.com/en-us/aspnet/core/signalr/java-client?view=aspnetcore-3.1 "ASP.NET Core SignalR Java client").\
We don't support .NET Core 5, so don't link the version 5 into your POM.

_Q: Can I get a token valid for 90 days?\
A: This is a trading API, so we need the customer to actively consent for a thirdparty accessing his or her data. So for this reason the answer is no.
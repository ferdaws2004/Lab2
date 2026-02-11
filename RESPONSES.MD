//question1
The XSD defines the contract of the SOAP service.
//question2
GetAccountRequest
 accountId : string
GetAccountResponse
 account : AccountType

DepositRequest
 accountId : string
 amount : decimal
DepositResponse
 newBalance : decimal
AccountType
 accountId : string
 owner     : string
 balance   : decimal
 currency  : string
//question3
targetNamespace="http://example.com/bank"
<wsdl:portType name="BankPort">
/​ws
http://localhost:8080/ws


//question 5

Withdraw operation allowing money withdrawal from an account.


- bank.xsd
- BankService.java
- BankEndpoint.java


- Successful withdraw
- Fault: insufficient balance



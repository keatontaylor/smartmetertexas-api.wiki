# Authenticate
POST `https://www.smartmetertexas.com/api/user/authenticate`
json data 
```
{
   "username":"xxx",
   "password":"xxx",
   "rememberMe":"true"
}
```
```
{
   "usr_id":"xxx",
   "is_rgstrd":"Y",
   "usr_type":"RES",
   "usr_frst_nm":"xxx",
   "usr_lst_nm":"xxx",
   "usr_eml":"xxx",
   "lang_pref":"en",
   "ai":"N",
   "smtStatus":"active",
   "smtStatuskey":"SMTPR_smtStatus",
   "token":"<JWT token>"
}
```

# On-Demand Read
## submit request
POST `https://www.smartmetertexas.com/api/ondemandread` json data
```
{
   "ESIID":"xxx",
   "MeterNumber":"xxx"
}
```
```
{
   "data":{
      "trans_id":"xxx",
      "correlationId":"xxx",
      "statusCode":"0",
      "statusReason":"Request submitted successfully for further processing"
   }
}
```
### error 2050
```
{
   "data":{
      "errorCode":"2050",
      "errorMessage":"SMT Internal error. Please try later or contact SMT Helpdesk."
   }
}
```
## Check results
POST `https://www.smartmetertexas.com/api/usage/latestodrread` json data 
```
{
   "ESIID":"xxx"
}
```
### pending
```
{
   "data":{
      "odrstatus":"PENDING",
      "odrread":"0",
      "odrusage":"0",
      "odrdate":"01/16/2020 15:29:14",
      "responseMessage":"SUCCESS"
   }
}
```
### complete
```
{
   "data":{
      "odrstatus":"COMPLETED",
      "odrread":"15350.534",
      "odrusage":"16.669",
      "odrdate":"01/16/2020 15:29:34",
      "responseMessage":"SUCCESS"
   }
}
```
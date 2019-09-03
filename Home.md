The API doc for NIBSS self service portal (Work still in progress)

**Base URI**
https://196.6.103.40/selfservicews/ws/tx


**1. Add institution type**
Endpoint: https://196.6.103.40/selfservicews/ws/tx/addinstitutiontype/{institutiontypename}
e.g:      https://196.6.103.40/selfservicews/ws/tx/addinstitutiontype/registrar

Expected Response (Success):  {"code":"registrar-2019-09-03-030435","message":"OK","status":"200"}

Expected Response (Failed):  {"message":"Institution type failed to create!","status":"500"}


**2. Add institution**
Endpoint: https://196.6.103.40/selfservicews/ws/tx/addinstitution/{institutiontype}/{institutionname}/{code}")
e.g:      https://196.6.103.40/selfservicews/ws/tx/addinstitution/17/datamax/923

Expected Response (Success):  {"message":"OK","status":"200"}


### ### ## # **### **3. Add role****




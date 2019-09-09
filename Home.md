The API doc for NIBSS self service portal (Work still in progress)

**Base URI**
https://196.6.103.40/selfservicews/ws/tx


**1. Add institution type**
Endpoint: https://196.6.103.40/selfservicews/ws/tx/addinstitutiontype/{institutiontypename}
e.g:      https://196.6.103.40/selfservicews/ws/tx/addinstitutiontype/registrar

Expected Response (Success):  {"code":"registrar-2019-09-03-030435","message":"OK","status":"200"}

Expected Response (Failed):  {"message":"Institution type failed to create!","status":"500"}


**2. Add institution**
Endpoint: https://196.6.103.40/selfservicews/ws/tx/addinstitution/{institutiontype}/{institutionname}/{code}
e.g:      https://196.6.103.40/selfservicews/ws/tx/addinstitution/17/datamax/923

Expected Response (Success):  {"message":"OK","status":"200"}


### ### ## # **### **3. Add role****



1.2   Services
1.   Add service
Endpoint:   https://196.6.103.40/selfservicews/ws/tx/addservice

Sample Request:
{"serviceName": "EPCCOS","serviceUrl":"https://apps.nibss-plc.com.ng/EPCCOS",
"serviceDescription":"testing"}

Expected Result: 
{
    "code": "EPCC-2019-09-06-120227",
    "message": "Service successfully created!",
    "status": "200"
}

2.   Edit service

Endpoint:   https://196.6.103.40/selfservicews/ws/tx/editservice

Sample Request:
{"serviceCode": "ASV -2019-09-09-113208", "serviceName":"ASV Portal 2"}

Expected Result:
{
    "message": "Service successfully edit!",
    "status": "200"
}

3.   Delete service
Endpoint:   https://196.6.103.40/selfservicews/ws/tx/deleteservice

Sample Request:
{"serviceCode": "EPCC-2019-09-06-031056"}

Expected Result:
{
    "message": "Service successfully deleted!!",
    "status": "200"
}
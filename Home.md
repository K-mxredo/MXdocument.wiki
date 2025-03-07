[PRODUCT]
Keytop 
路内停车收费系统 V2.7.1
[TYPE]
Sensitive Data Exposure

[DESCRIPTION]
A Sensitive Data Exposure  vulnerability exists in the "路内停车收费系统 V2.7.1",.The system's API is vulnerable to unauthorized access, allowing unauthenticated users to exploit certain interfaces and retrieve sensitive user data  posing a critical security risk.

[DETAILS]
A Sensitive Data Exposure vulnerability has been identified in the  application. The vulnerability allows attackers to exploit certain interfaces and retrieve sensitive user data such as names, usernames, and passwords, posing a critical security risk.  

1.The system's API is vulnerable to unauthorized access,use "saas/commonApi/park/getParks" allows retrieval of all parking lot information.
![图片](https://github.com/user-attachments/assets/63fe90a2-dd0c-462c-816b-91a9a30c3b29)

2.By utilizing parameter "parkCode" obtained from API "saas/commonApi/park/getParks" , using API "saas/user/searchUser" one can query detailed personnel data within the targeted parking lot, including user names, account credentials, and passwords.
![图片](https://github.com/user-attachments/assets/3e86bbb7-e806-4cd5-9327-30e9ffb1e574)


[Mitigation & Fix Recommendations]
Unauthorized access is prohibited. Implement server-side authorization checks to enforce access control.
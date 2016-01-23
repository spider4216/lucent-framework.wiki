## Install CMF Lucent
Install CMF Lucent is quite simple. First of all make sure that your server satisfies all requirements:
1. PHP 5.6+
1. DB MySQL

After deploy CMF Lucent you can start install it.
**First step** - think about how your project will be called and type it in > Project Name field. Then select language. Right now the system CMF Lucent maintain only two languages - **English and Russian**
![](blob:https://drive.google.com/070190d8-fbf9-4a47-bd0e-f58670539e58)

Notice!
Before install the system, make sure, all configuration files were deleted:
app/config/database.json
app/config/main.json
app/config/tests.json

After that as second step fill all user information in “User” part. With this data you can sign in as admin.
<img>

In Database part specify all neccessary information. Right now the CMF Lucent maintain only MySQL compatibility.
<img>

At the end of installation specify “Database tests connection” for tests.
Notice!
Protocol must be specified In in “Domain” field. This field helps to the system test all Lucent funtionality.
<img>

After that, review whole specifed information and click on the button “install now” to finish installation.

Congratulation, The CMF Lucent was successfully installed
<img>
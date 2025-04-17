**VPN for main campus students, visitors, and undergraduates**\
Fill out [this form](https://nam02.safelinks.protection.outlook.com/?url=https%3A%2F%2Facrobat.adobe.com%2Fid%2Furn%3Aaaid%3Asc%3AVA6C2%3Ab3bbd5e3-5223-402f-9696-9db71c21dde6&data=05%7C02%7Cag4522%40cumc.columbia.edu%7C99304dd545be474d1c5408dcb0b05861%7Cb0002a9b0017404d97dc3d3bab09be81%7C0%7C0%7C638579518649496524%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=MD7CPWJpy2OUtSePAA7Q4XhSMo2Oi6aWuN8IfGXWxAs%3D&reserved=0) and follow the directions [here](https://www.it.cuimc.columbia.edu/get-help/knowledge-base/about-cuimc-vpn).

**Setting up remote interpreter**\
You can use the server python interpreter rather than a local interpreter, which avoids the need for installing software on your local device. Unfortunately, you can only access server files when running with the server interpreter. Additionally, this interpreter only should be used for small jobs, as it may take precedent over existing server jobs. 
1. In pycharm, navigate to Interpreter Settings by clicking on interpreter button on bottom right
2. Add new interpreter -> On SSH
3. For host, enter current lab IP address. For username, enter uni
4. For password, use server password
5. Navigate to ifs/data/glab/conda/envs/general/bin/python3

**SSH into server**\
In the terminal, use the command `ssh UNI@SERVER_IP`
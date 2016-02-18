Windows authentication
----------------------
Domain = hostname (or IP) of the computer
User = any user on the domain
Password = mandatory (no password doesn't work)

Firewall and network parameters
-------------------------------
All:
- in Firewall, add inbound rule for port PORT
or in DOS: netsh firewall add portopening protocol=TCP port=PORT name="Test" profile=ALL & netsh firewall add portopening protocol=TCP port=PORT name="Test" profile=CURRENT

>=Windows 7? :
- in DOS: netsh http add urlacl url="http://HOST:PORT/" user=everyone

>=Windows XP? :
- in Control Panel > Network Connections > Local Area Network > Properties > File and Printer Sharing for Microsoft Networks
- in Explorer > Tools > Folder Options... > View > File Sharing enabled, uncheck Use simple file sharing (Recommended)
or in DOS: echo Windows Registry Editor Version 5.00 > %TEMP%\disableSFS.reg
echo. >> %TEMP%\disableSFS.reg
echo [HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Lsa] >> %TEMP%\disableSFS.reg
echo "forceguest"=dword:00000000 >> %TEMP%\disableSFS.reg

regedit /s /i %TEMP%\disableSFS.reg
del %TEMP%\disableSFS.reg

For SSL : http://stackoverflow.com/questions/11403333/httplistener-with-https-support
- in DOS: netsh http add urlacl url="https://HOST:SSLPORT/" user=everyone
Linux:
openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 365
(password test, Country=FR, CN=localhost)
openssl pkcs12 -inkey key.pem -in cert.pem -export -out bob_pfx.pfx
(password test, puis rien)

CMD NORMAL:
mmc
Add remove snap-in certificate (my computer)
Import bob_pfx.pfx
let in Personal
Copy-paste in Trusted...

CMD ADMIN:
netsh http add urlacl url="https://HOST:SSLPORT/" user=everyone
httpcfg.exe set urlacl /u https://HOSTXP:SSLPORT/ /a "O:AOG:DAD:(A;;RPWPCCDCLCSWRCWDWOGA;;;S-1-0-0)"
netsh http add sslcert ipport=0.0.0.0:SSLPORT certhash=2c3eb693397dcb547e56d07dcacfd91d31116eb2 appid={7a312385-a2f0-4c71-9b7d-a22ab0aa7a00}
httpcfg set ssl -i 0.0.0.0:SSLPORT -h 2c3eb693397dcb547e56d07dcacfd91d31116eb2 /g "{7a312385-a2f0-4c71-9b7d-a22ab0aa7a00}"
certhash=thumbprint (look at mmc)
appid=assembly product id

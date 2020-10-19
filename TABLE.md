|  Setting | Optional? | Accepted Parameters |Description  |
|---|---| --- | --- |
| token | No | N/A | Your API key, generated from iAuditor. [Click here for guidance](https://support.safetyculture.com/integrations/how-to-get-an-api-token/)
| Below options are only available in version >2.1, ensure you update if you wish to use them. |  |  | 
| ssl_cert | Yes |  | The path to a CA_BUNDLE file or directory with certificates of trusted CAs - This config option is currently under testing and may not work. Please let us know if you need to use this and we can test it with you.
| proxy_http | Yes but both HTTP and HTTPS must be filled out if one is used | N/A | If you use a proxy, you can enter it here. (HTTP Traffic)
| proxy_https | Yes but both HTTP and HTTPS must be filled out if one is used | N/A | If you use a proxy, you can enter it here. (HTTPS Traffic)
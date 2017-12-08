Encrypt and decrypt connectionString in web config file using Visual Studio asp.net_regiis.exe in Visual studio developer console

Encrypt 
`aspnet_regiis.exe -pef "connectionStrings" "C:\Projects\PasswordValidation\dol-whd-14c\DOL.WHD.Section14c.Api" -prov "DataProtectionConfigurationProvider"`

Decrypt 
`aspnet_regiis.exe -pdf "connectionStrings" "C:\Projects\PasswordValidation\dol-whd-14c\DOL.WHD.Section14c.Api"`


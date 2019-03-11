# Welcome to the YubiKey-Enrollment wiki!

This is a Work In Progress tool, it comes with no warranty or support.

Pre requisites:
* PowerShell Version 5
* Active Directory PowerShell module
* Yubikey Manager (https://www.yubico.com/products/services-software/download/yubikey-manager/)
* Microsoft Enterprise PKI


## Quick Start Guide
Download Zip-file containing script, config and Resources folder.
Install the required pre requisites.

Create templates for YubiKey Smart Card certificate and Enrollment Agent.
Enroll a Certificate Request Agent cert on the user running the script

Edit config.xml
config.xml explanation


* <Ykman>C:\Program Files\Yubico\YubiKey Manager\ykman.exe</Ykman> - Path to YubiKey Manager
* <SignerCert>35B332BBA72BB3752E68110C60569A8A5A5C43BF</SignerCert> - Thumbprint of Enrollment Agent certificate
* <EncryptionKey>wPEyMOn83mB@2Fg$</EncryptionKey> - Encryption key used to encrypt data, needs to be between 32-64 chars
* <CertTemplate>YubiKey</CertTemplate> - YubiKey Smart Card certificate template
* <WriteToAD>true</WriteToAD> - if true, PIN, PUK, Smartcard serial will be stored in AD on the selected attribute
* <ADAttribute>houseIdentifier</ADAttribute> - AD Attribute to store PIN, PUK and Smartcard serial
* <DeleteOTP>true</DeleteOTP> - If true, both OTP keys will be deleted on the YubiKey
* <DeleteCachedSC>true</DeleteCachedSC> - If true, all cached smart card certs will be deleted under the user account running the script



If WriteToAD is set to true, make sure that the user has write-access to the specified AD Attribute. 
**Make sure the selected AD attribute can hold at least 1024 chars, preferrably 2048**

List user attributes and their limit (rangeupper)

`
$schema =[DirectoryServices.ActiveDirectory.ActiveDirectorySchema]::GetCurrentSchema()
$schema.FindClass('user').optionalproperties | select name,rangeupper
`

It might also be good to use an attribute where you can set the confidentiality bit, so it can be hidden from normal users. 





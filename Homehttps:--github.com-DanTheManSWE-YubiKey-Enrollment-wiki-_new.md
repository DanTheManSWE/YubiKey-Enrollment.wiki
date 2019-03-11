# Welcome to the YubiKey-Enrollment wiki!

This is a Work In Progress tool, it comes with no warranty or support.

Pre requisites:
* PowerShell Version 5
* Active Directory PowerShell module
* Yubikey Manager (https://www.yubico.com/products/services-software/download/yubikey-manager/)


## Quick Start Guide
Download Zip-file containing script, config and Resources folder.
Install the required pre requisites.
Edit config.xml

If WriteToAD is set to true, make sure that the user has write-access to the specified AD Attribute. 
**Make sure the selected AD attribute can hold at least 1024 chars, preferrably 2048**

List user attributes and their limit (rangeupper)
`
$schema =[DirectoryServices.ActiveDirectory.ActiveDirectorySchema]::GetCurrentSchema()
$schema.FindClass('user').optionalproperties | select name,rangeupper
`
It might also be good to use an attribute where you can set the confidentiality bit, so it can be hidden from normal users. 

config.xml explanation
`
<Configuration>
    <Ykman>C:\Program Files\Yubico\YubiKey Manager\ykman.exe</Ykman>
    <SignerCert>35B332BBA72BB3752E68110C60569A8A5A5C43BF</SignerCert>
    <EncryptionKey>2fyxFMmfK8Q44TsX</EncryptionKey>
    <CertTemplate>YubiKey</CertTemplate>
    <WriteToAD>true</WriteToAD>
    <ADAttribute>houseIdentifier</ADAttribute>
    <DeleteOTP>true</DeleteOTP>
    <DeleteCachedSC>true</DeleteCachedSC>
</Configuration>
`



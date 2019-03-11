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
**Make sure the selected AD attribute can hold at least 1024 chars**
List user attributes and their limit (rangeupper)
`$schema =[DirectoryServices.ActiveDirectory.ActiveDirectorySchema]::GetCurrentSchema()
## I'm looking for user attributes and the property I'm looking for is an optional attribute
## The rangeUpper attribute is what tells us the max length of what can go into that particular attribute
$schema.FindClass('user').optionalproperties | select name,rangeupper`




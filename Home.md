# Continuous 

Continuous is set of useful nuget packages making managing some parts of Windows easier from c# code. 
For know almost done are libraries for managing: 

* Windows Services
* Users and User's local groups

## Prerequisites
 
1. Make sure you have powershell 2.0 on your machine
2. You must set powershell execution policy at least to remote-signed. It is necessary to run embedded scripts.
3. Invoking some methods, like creating windows service required special permissions from your account. So please not be surprised if some permission-exceptions will occur and make sure your account have all the necessary rights. For local debugging session running your visual studio with administrative rights will be enough. 

## How to start

The main Nuget package is _Continuous.Management_ - it contains all common functionality for the rest of continuous packages and the factory for creating instances of all downloaded _continuous _packages. Don't bother to download it separately - it will be installed by the way.


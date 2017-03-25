# Continuous 

Continuous is set of useful nuget packages making managing some parts of Windows easier from c# code. For know almost thone are packages for managing:
* [Windows Service](https://github.com/jarzynam/continuous/wiki/Windows-Service)
* [Users and User's local groups](https://github.com/jarzynam/continuous/wiki/User)

## Prerequisites
 
1. Make sure you have powershell 2.0 on your machine
2. You must set powershell execution policy at least to remote-signed. It is necessary to run embedded scripts.
3. Invoking some methods, like creating windows service required special permissions from your account. So please not be surprised if some permission-exceptions will occur and make sure your account have all the necessary rights. For local debugging session running your visual studio with administrative rights will be enough. 

## How to start

The main Nuget package is _Continuous.Management_ - it contains all common functionality for the rest of continuous packages. Don't bother to download it separately - it will be installed and extended by the way.

For you, important is _ContinouosManagementFactory_ class for creating core instances for all related packages. 
Creating new instance of the factory: 

`var factory = new ContinuousManagementFactory();`

If you have installed _Continuous.WindowsService_ nuget package, you can create shell instance for managing windows services:

`var shell = _factory.WindowsServiceShell();`

If you have installed _Continuous.User_ nuget package, you can create shells for managing users and local user groups: 

    var localGroupShell= _factory.LocalUserGroup();
    var userShell = _factory.UserShell();


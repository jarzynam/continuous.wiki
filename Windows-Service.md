This package provides methods for managing windows services. 

# How to start

Create shell instance: 
    
    var factory = new ContinuousManagementFactory();
    
    var _shell = factory.WindowsServiceShell();

# Get service 
Get comprehensive information about service:
    
    var service = _shell.Get(serviceName);

where `serviceName` is windows service name (not display name). It will return `null` if service not found. 
 
# Install service 
## simple
Install service by providing only name and path to service file: 
    
    _shell.Install(serviceName, servicePath);

`servicePath `is full path to service executable file, like `"C:\Test\bin\WindowsServcie.exe"`

## advanced
Install service by providing full service-options class: 
    
     var configuration = new WindowsServiceConfiguration()
            {
                Name = "TestService2",
                DisplayName = "Nice test service",
                Path = "C:\\CompiledTestService\\EmptyTestService.exe"
            };
    
    _shell.Install(configuration);

In the simplest usage of installing service with custom configuration you must provide at least `Name`, `DisplayName` and `Path`
# Uninstall service
uninstall process even if is running: 

    _shell.Uninstall(serviceName); 

if you provide wrong `serviceName` the `RuntimeException` will occur. 

# Start service

# Stop service

# Change service user

# Get service status 

This package provides functionality for managing user's accounts and user's local groups in basic scenarios. 

# How to start
Before you start see [main prerequisites](https://github.com/jarzynam/continuous/wiki#prerequisites).
    
    var factory = new ContinuousManagementFactory();
    
    var _userShell = factory.UserShell();
    var _groupShell = factory.LocalUserGroup();


# Create user
Add new user: 

    var user =  new UserModel
            {
                Name = "testUser1",
                FullName = "Test User 1",
                Description = "Delete this user after tests",
                Password = "Test123",
                Expires = new DateTime(2018, 01, 01)
            };
    
    _userShell.Create(user);

Leave `Expires = null` if user account should never expire. 
If you try add user with already existing name, the `InvalidOperationException` will occur. 

# Remove user
Remove existing user: 

    _userShell.Remove(userName);

if you try remove non-existing user the `InvalidOperationException` will occur.

# Get user
Get existing user: 
    
    var user = _userShell.Get(userName);

If you try get non-existing user the `InvalidOperationException` will occur.

# Create local user group

# Remove local user group

# Get local user group 

# Assign user to local user group


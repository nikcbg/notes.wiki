# Vault

- `vault server -dev` - command that starts Vault in "dev" mode. This mode is good for experimenting with Vault. `Never, ever run a "dev" mode server in production. It is insecure and will lose data on every restart (since it stores data in-memory). It is only made for development or experimentation.` 
- `export VAULT_ADDR='http://127.0.0.1:8200'` - before you can execute any commands, you need to set the VAULT_ADDR environment variable. This will configure the Vault client to talk to your "dev" server.The exact command to run it is in the output of the server startup command.

----------------------------------------------------------------------------------------------------------------
### Common commands:
- read - Read data and retrieves secrets
- write - Write data, configuration, and secrets
- delete - Delete secrets and configuration
- list - List data or secrets
- login - Authenticate locally
- agent - Start a Vault agent
- server - Start a Vault server
- status - Print seal and HA status
- unwrap - Unwrap a wrapped secret

### Other commands:
- audit - Interact with audit devices
- auth - Interact with auth methods
- kv - Interact with Vault's Key-Value storage
- lease - Interact with leases
- namespace - Interact with namespaces
- operator - Perform operator-specific tasks
- path-help - Retrieve API help for paths
- plugin - Interact with Vault plugins and catalog
- policy - Interact with policies
- print - Prints runtime configurations
- secrets - Interact with secrets engines
- ssh - Initiate an SSH session
- token - Interact with tokens

---------------------------------------------------------------------------------------------------------------
### Userpass backend authentication method with Vault

- `vault auth enable userpass` - method allows users to authenticate with Vault using a username and password combination
- `vault write auth/userpass/users/bgood password=badpassword` - written to endpoint `auth/userpass/users/` and created a user `bgood` with a password `badpassword` 
- `vault login -method=userpass username=bgood` - to authenticate against Vault, specify method of authentication which is `userpass` and specify the username which is `bgood` and enter password when prompted which is `badpassword`
- `vault token revoke <your_token_here> - revokes token if exists 
- `vault delete auth/userpass/users/bgood` - deletes user if exists 
- `vault list auth/userpass/users` - list existing users in the specified path 
---------------------------------------------------------------------------------------------------------------
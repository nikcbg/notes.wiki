# Vault

## Managing Secrets with Vault - Udemy video's

- `vault server -dev` - command that starts Vault in "dev" mode. This mode is good for experimenting with Vault. `Never, ever run a "dev" mode server in production. It is insecure and will lose data on every restart (since it stores data in-memory). It is only made for development or experimentation.` 
- `export VAULT_ADDR='http://127.0.0.1:8200'` - before you can execute any commands, you need to set the VAULT_ADDR environment variable. This will configure the Vault client to talk to your "dev" server.The exact command to run it is in the output of the server startup command.
- `vault login` - login as `root`, will be prompted to enter root token.
- `@` symbol specifies a file name in Vault.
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

- `vault auth enable userpass` - enable users to authenticate with Vault using a username and password combination
- `vault write auth/userpass/users/bgood password=badpassword` - written to endpoint `auth/userpass/users/` and created a user `bgood` with a password `badpassword` 
- `vault login -method=userpass username=bgood` - to authenticate against Vault, specify method of authentication which is `userpass` and specify the username which is `bgood` and enter password when prompted which is `badpassword`
- `vault token revoke <your_token_here>` - revokes token if exists 
- `vault delete auth/userpass/users/bgood` - deletes user if exists 
- `vault list auth/userpass/users` - list existing users in the specified path 
---------------------------------------------------------------------------------------------------------------
### GitHub backend authentication method with Vault

- `vault auth enable github` - enable GitHub backend to authenticate with Vault 
- `vault write auth/github/config organization=<your_github_org_name>` - allow access to GitHub organization 
- `vault write auth/github/map/teams/default value=default` - default Vault policy for teams in general, assigning default policy to all teams in GitHub.
- `vault login -method=github token=<your_github_personal_token_here>` - to authenticate Vault with GitHub
-------------------------------------------------------------------------------------------------------------
### LDAP backend authentication method with Vault
- `assuming you have LDAP server running, every LDAP server is different on how it is created, how objects are organized, how it is structured. `
- `vault auth enable ldap` - enable LDAP backend to authenticate with Vault, allow Vault to talk to your LDAP server 
- `vault write auth/ldap/config url="ldap://localhost" binddn="cn=admin,dc=example,dc=org" userattr="uid" bindpass='admin' userdn="ou=Users,dc=example,dc=org" groupdn="ou=Groups,dc=example,dc=org"` - allow access to LDAP server, configuration for enabling LDAP authentication
- `vault policy write dev_policy /path/to/your/policy/and/file_name.hcl` - upload Vault authorization policy to Vault server, allow developers to create, read and delete secrets under `secret/dev` path and deny rights under `secret/admin` path, see the policy below:  
```
path "secret/dev/*" {
  capabilities = ["create","read","delete","update","list"]
}

path "secret/admin" {
  capabilities = ["deny"]
}
```

- `vault policy write admin_policy /path/to/your/policy/and/file_name.hcl` - upload Vault authorization policy to Vault server, allow admins to create, read and delete secrets under `secret/admin` path and read rights under `secret/dev` path, see the policy below: 
```
path "secret/dev/*" {
  capabilities = ["read"]
}

path "secret/admin/*" {
  capabilities = ["create","read","delete","update","list"]
}
```
- `vault write auth/ldap/groups/dev policies=dev_policies` - associate the developer policy with the LDAP groups within Vault, so when a developer logs in the dev policy will be associated with the developer login. 
- `vault write auth/ldap/groups/admin policies=admin_policies` - associate the admin policy with the LDAP groups within Vault, so when an admin logs in the admin policy will be associated with the admin login. 
- `vault login -method=ldap username=<LDAP_user_name>` - to authenticate (login) Vault with LDAP user
- `vault kv put secret/dev/foo value=bar` - test write a secret in the dev area on the LDAP server 
----------------------------------------------------------------------------------------------------------------
### Vault Tokens
- Tokens are primary authentication method within Vault 
- Vault has internal token store where it keeps those tokens. 
- Tokens can be static (never expires, e.g. root token) or dynamic (expire after certain time, can be renewed)
- Policies determine what an identity is allowed or not allowed to do 
- Child tokens can be created from parent tokens
   - Child token inherits everything from the parent token
   - Revoking a parent token invalidates all children tokens
- All non-root tokens have Time-to-Live (TTL) value
- TTL represents period of validity from creation or last renewal 
- Root token do not have TTL assigned by default, however you can optionally create root token with TTL
- When TTL passes, the token is automatically revoked
- `vault token create -policy="dev_policy"` - create authentication token that has `dev` policy attached to it
- to revoke a token you need to log back in with root token and then revoke the token you want to revoke
- `vault token revoke -accessor <your_accessor_here>` - to revoke a non root token 
- `vault read -wrap-ttl="1h" secret/mysecret` - read secret, request secret in wrapped response, it will generate wrapped token, accessor and ttl value
----------------------------------------------------------------------------------------------------------------
### Access Authorization 
- `vault policy write dev-team-policy dev-team-policy.hcl` - upload policy to Vault, `dev-team-policy` - name of your policy, `dev-team-policy.hcl` - file with policy configuration
- `vault policy write ops-team-policy ops-team-policy.hcl` - upload policy to Vault, `ops-team-policy` - name of your policy, `ops-team-policy.hcl` - file with policy configuration
- `vault policy list` - list Vault policies 
- `vault token create -policy=dev-team-policy` - create token for specific policy in this case `dev-team-policy`
- `vault policy delete dev-team-policy` - delete Vault policy, `dev-team-policy` policy to be deleted, default and root policies cannot be deleted.
- `vault policy read default` - read Vault policy, in this case reading default Vault policy.
--------------------------------------------------------------------------------------------------------------
### Secret Backends
- secret backend is responsible for generating and storing secrets, it is like a plugin for Vault that generates secrets for external services like databases, AWS etc..
- AWS secret backend is used to generate AWS access credentials on demand based upon IAM policy that you define.
- You need to create IAM user that Vault will use to authenticate with AWS.
- `vault secrets enable aws` - enable AWS secret backend in Vault, mounting AWS backend in Vault
- `vault write aws/config/root access_key=your_IAM_user_access_key secret_key=your_IAM_user_secret_key` - configures the Vault AWS backend, tells the Vault backend who (user) to login to AWS
-  - create an IAM policy to govern dynamic users, Vault tells AWS to create users when we need them with specific permissions, the IAM policy is attached to a role in Vault that allows developers to deploy EC2 instances in AWS, `vault write aws/roles/dev_deploy policy=@policy_name.hcl`.
- `vault write aws/config/lease lease=5m lease_max=24h` - specify default lease/TTL time for any AWS secret, default lease time is 5m and when the lease is renewed it is extended to 24h.
- `vault renew <lease_id_here>` - renew the lease of a token

-------------------------------------------------------------------------------------------------------------

### Vault file storage backend

- This is example of Vault storage backend configuration file:

```
storage "file" {
   path = "c:/dev/vault_data"
}

listener "tcp" {
  address = "127.0.01:8200"
  tls_disable = 1

```

-----------------------------------------------------------------------------------------------------

### Vault Training 

- The barrier is a cryptographic seal around the Vault
- All data that flows between Vault and the storage backend passes through the barrier



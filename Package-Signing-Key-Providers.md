# Introduction
To ensure package integrity, packages hosted by the armory are signed. The armory supports four types of providers for the signing key:

* **Local**: The key is saved locally in a file located in the armory root named `private.key`. It is optionally protected with a password.
* **AWS**: The signing key can be retrieved from AWS Secrets Manager. The key is not protected by a password.
* **Hashicorp Vault**: The signing key can be retrieved from a Vault instance. The key is not protected by a password.
* **External**: The armory is not responsible for signing packages or the index. These tasks are handled by an external process. This could be useful for integration into a CI/CD pipeline where the CI/CD pipeline signs packages.

# Providers
## Local Signing Key Provider
The local signing key provider is suitable for single server armory installations. The key is generated during initial setup and is stored at `<armory-root>/private.key`. If you wish to put a password on the key, you can do so during initial setup. You will be asked for the password every time you start the server.

## AWS Signing Key Provider
The AWS signing key provider is ideal for deployments of the armory server in AWS. It supports retrieving a signing key from AWS Secrets Manager. If using this provider, ensure that the EC2 instance(s) running the armory has permission in IAM to access the key in Secrets Manager. Two pieces of information are required for this provider:

1. The name of the secret in Secrets Manager
2. The AWS region where the secret is stored. The default is `us-west-2`.

This information can be supplied:

* During initial setup
* Through the command line using the `--aws-key-name` or `-a` flags for the secret name and `--aws-region` or `-g` flags for the AWS region
* Via environment variables: `ARMORY_AWS_SIGNING_KEY` for the secret name and `ARMORY_AWS_REGION` for the AWS region

Use of a password is not supported for keys retrieved from Secrets Manager. To generate a key, use the application's `genkey` command:
```
./external-armory genkey

[*] Package signing key successfully generated:
Public key:
RWRivrpg7uhllOHsss2ZDi3X/hEZeKmfH0UH5A1H7R/2Be7MO9VOY3jn

Private key:
untrusted comment: minisign encrypted secret key
RWRTY0IywqmY1jaObUzZYO5JeMWCvIaE0silteS6TRNp7mJ7p6oAAAACAAAAAAAAAEAAAAAAKMitUsEMB2rpk/zssoNOaIYqZFd5HXqDqX5aXf0sryn8Xk8pcHIEyNDvn5GaFBttn7HrXt9unTb9GrENfTwkXhPF4OHK0na7nIRmdtvy0+dnfw1EmIGpHvT3Y22U1P7/spYkdrA13og=
```

**Do not use the `-p` option to set a password. Keys generated with a non-blank password will not work with the AWS signing key provider.**

The entire content of the private key (both lines) needs to be stored in Secrets Manager. For example, through the management console, creating the secret for the signing key above would look like this:

![image](https://github.com/sliverarmory/external-armory/assets/84349012/7f5f7e5d-e41f-4119-a8c8-3ac12848e0f4)

## Vault Signing Key Provider
The Vault signing key provider supports retrieval of signing keys from a key-value store in Vault through an assigned approle. The provider requires the following information:

1. The location of the vault, supplied as a URL
2. The approle path. The default is `approle`.
3. The approle Role ID, supplied as a GUID.
4. The approle Secret ID, supplied as a GUID. The provider does not support unwrapping tokens.
5. The path to the signing key data in the vault. The path has two components: the path of the secret itself and the name of the field whose value contains the key. The name of the field must be appended to the end of the path. For example, if the path to the key in the vault is `secrets/armory/signingkey`, and the field is `key`, the path supplied to the provider would be `secrets/armory/signingkey/key`.

This information can be supplied to the provider through the following methods:

* During initial setup
* Through the command line:
  * `--vault-url` or `-u`: The location of the vault (URL)
  * `--vault-approle-path` or `-L`: The approle path
  * `--vault-role-id` or `-i`: The GUID for the approle Role ID
  * `--vault-secret-id` or `-s`: The GUID for the approle Secret ID
  * `--vault-path` or `-P`: The path to the signing key as described above
* Through environment variables
  * `ARMORY_VAULT_ADDR`: The location of the vault (URL)
  * `ARMORY_VAULT_APP_ROLE_PATH`: The approle path
  * `ARMORY_VAULT_APP_ROLE_ID`: The GUID for the approle Role ID
  * `ARMORY_VAULT_APP_SECRET_ID`: The GUID for the approle Secret ID
  * `ARMORY_VAULT_SIGNING_KEY_PATH`: The path to the signing key as described above

Use of a password is not supported for keys retrieved from Vault. To generate a key, use the application's `genkey` command:
```
./external-armory genkey -f signing.key

[*] Package signing key successfully generated:
Public key:
RWRivrpg7uhllOHsss2ZDi3X/hEZeKmfH0UH5A1H7R/2Be7MO9VOY3jn

Private key:
untrusted comment: minisign encrypted secret key
RWRTY0IywqmY1jaObUzZYO5JeMWCvIaE0silteS6TRNp7mJ7p6oAAAACAAAAAAAAAEAAAAAAKMitUsEMB2rpk/zssoNOaIYqZFd5HXqDqX5aXf0sryn8Xk8pcHIEyNDvn5GaFBttn7HrXt9unTb9GrENfTwkXhPF4OHK0na7nIRmdtvy0+dnfw1EmIGpHvT3Y22U1P7/spYkdrA13og=
```

**Do not use the `-p` option to set a password. Keys generated with a non-blank password will not work with the Vault signing key provider.**

The following section shows a sample set up in Vault. The path for the signing key will be `secrets/armory/signingkey`, and the signing key will be stored with a key of `key`.

Enabling a key-value secrets engine at `secrets/armory`:
```bash
$ vault secrets enable -path=secrets/armory kv
Success! Enabled the kv secrets engine at: secrets/armory/
```

Storing the signing key:
```bash
$ vault kv put -mount=secret/armory/signingkey key=@signing.key
Success! Data written to: secrets/armory/signingkey
```
`signing.key` is the signing key we generated using the `genkey` command above.

Verifying that the key was written correctly:
```bash
$ vault kv get secrets/armory/signingkey
=== Data ===
Key    Value
---    -----
key    untrusted comment: minisign encrypted secret key
RWRTY0IywqmY1jaObUzZYO5JeMWCvIaE0silteS6TRNp7mJ7p6oAAAACAAAAAAAAAEAAAAAAKMitUsEMB2rpk/zssoNOaIYqZFd5HXqDqX5aXf0sryn8Xk8pcHIEyNDvn5GaFBttn7HrXt9unTb9GrENfTwkXhPF4OHK0na7nIRmdtvy0+dnfw1EmIGpHvT3Y22U1P7/spYkdrA13og=
```

Looks good. Let's keep going.

The following policy will be applied to the signing key (`armory-policy.hcl`):
```
path "secrets/armory/*" {
  capabilities = [ "read" ]
}
```
Since the signing key is the only secret being stored, `*` is fine, but you can be more granular if you wish.

Uploading the policy to Vault:
```bash
$ vault policy write armory-policy armory-policy.hcl
Success! Uploaded policy: armory-policy
```

Now, we will create an approle for the Armory. We will keep the armory app role separate by giving it its own path (`armory`):
```
$ vault auth enable -path=armory approle
Success! Enabled approle auth method at: armory/
```

Then we will create the actual approle and apply the `armory-policy` policy to it that we created earlier:
```bash
$ vault write auth/armory/role/armory-server token-policies="armory-policy" token_ttl=60s token_max_ttl=60s
Success! Data written to: auth/armory/role/armory-server
```

We will then grab the role ID:
```bash
$ vault read -field=role_id auth/armory/role/armory-server/role-id
9838aec3-d862-15a2-9818-f81c7b4e956d
```

And the secret ID:
```bash
$ vault write -force auth/armory/role/armory-server/secret-id
Key                   Value                                                                                                                                                                                                                                                                                    
---                   -----                                                                                                                                                                                                                                                                                    
secret_id             3bcd8c7f-591d-a252-6144-4e676d7486c8                                                                                                                                                                                                                                                     
secret_id_accessor    94e60614-46ac-5ded-d85a-7e5693e82df5                                                                                                                                                                                                                                                     
secret_id_num_uses    0                                                                                                                                                                                                                                                                                        
secret_id_ttl         0s
```

We now have all of the information that the signing key provider requires to use Vault. The URL, approle path, role ID, secret ID, and signing key path can be provided on the command line, through environment variables, or during initial setup.

## External Signing Key Provider
The external signing key provider relies on a separate process to take care of signing each package and the index. The provider requires the [Minisign](https://jedisct1.github.io/minisign/) public key that corresponds to the private key that the separate process is using to sign packages and the index. The public key can be provided:

* During initial setup
* Via the command line using the `--public-key` / `-K` option
* Through the `ARMORY_EXTERNAL_PUBLIC_KEY` environment variable

You can generate a key using the `genkey` subcommand. Optionally, you can use the `-f` option to output a file containing the private key and the `-p` option to encrypt the private key with a password:
```
./external-armory genkey -p

[!] *** Keys generated with a non-blank password are not compatible with the AWS and Vault key providers *** [!] 

? Private key password: ************************

[*] Package signing key successfully generated:
Public key:
RWRid4fF95U4EFzMUx+IFHgAFPJhvHgnRO96xKEQ3cmUOcJ7IA/QAIWK

Private key:
untrusted comment: minisign encrypted secret key
RWRTY0IyLUSA4jjB5OGIi+U26GRpX8Gv3iUsZJH0w7Pk58WjdDMAAAACAAAAAAAAAEAAAAAARTJirI2hMzXaQBS4MW22y/Ex3v64NXP0Sh8/Ou6JLFbIOW8gZuplftIQHvEuYz3okMS6sIn+dbr12z3NxF1/DeErRm4pqTF9oyDdgG3dJyay4018gGQ0sXa+vXlJLcNp70hZ58+gvbQ=
```
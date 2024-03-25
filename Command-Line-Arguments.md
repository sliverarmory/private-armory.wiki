# Introduction
This page describes the command line arguments for the armory server. Most command line arguments are documented in the help (`-h` / `--help`) for each command.

# Root Command
The root command is the command used to run the server. The options you can specify in the configuration file can be specified here. Note that command line arguments will **not** be automatically written to the configuration file, except when the server is started for the first time. That allows you to test configuration changes before committing them to the configuration file. You can use the update flag, described below, to write the changes made at the command line to the configuration file.

The options you can provide to the root command are:
```
  -c, --config string                             Config file path
  -A, --disable-authentication                    Disable authentication token checks
  -m, --domain string                             The domain name or IP address that clients will use to connect to the armory
  -t, --enable-tls                                Enable TLS for the armory (certificates must be placed in <armory-root>/certificates, see documentation)
  -h, --help                                      help for armory-server
  -l, --lhost string                              Listen host
  -p, --lport uint16                              Listen port (default 8888)
  -R, --read-timeout string                       HTTP read timeout expressed as a duration (default "1m")
  -r, --refresh                                   Force refresh of armory index (may require password input)
  -d, --root-dir string                           Root armory directory (must be writable)
  -g, --signing-provider string                   Signing provider name (supported providers: local, aws, vault, external)
  -n, --signing-provider-options stringToString   Options for the signing key provider specified as KEY1=VALUE1,KEY2=VALUE2... (default [])
  -s, --storage-provider string                   Storage provider name (supported providers: local, s3)
  -o, --storage-provider-options stringToString   Options for the storage provider specified as KEY1=VALUE1,KEY2=VALUE2... (default [])
  -u, --update                                    Update server config file based on command line arguments and environment variables
  -W, --write-timeout string                      HTTP write timeout expressed as a duration (default "1m")
```

As mentioned above, most command line arguments are self explanatory, but some have considerations or specific syntax to be aware of. Those commands are outlined below.

## Configuration File (`-c` / `--config`)
Use the configuration file flag to specify a configuration file to use to start the server. The path can be specified using any supported storage provider. For example, if you want to use a configuration file from a locally mounted file system, you would specify it this way:
```
./armory-server -c /path/to/my/config.json
```
You could also use a configuration file from an S3 bucket:
```
./armory-server -c s3://my-bucket/path/config.json
```

When a configuration file is specified, the root directory (`-d`, `--root-dir`), storage provider (`-s` / `--storage-provider`), storage provider options (`-o`, `--storage-provider-options`), signing provider (`-g`, `--signing-provider`), and signing provider options (`-n`, `--signing-provider-options`) are ignored. The configuration file takes precedence over those options.

## Disable Client Authentication (`-A`, `--disable-authentication`)
Use this flag to disable client authentication. This flag does not disable administrative functions.

## Enable TLS (`-t`, `--enable-tls`)
This option enables TLS for the armory. Certificates must be placed in the `certificates` directory in the armory's root directory. The private key must be named `armory.key` in this directory. The signed certificate file must be named `armory.crt` in this directory. If you enable TLS and the armory cannot find these files, it will ask you for them and copy them into the `certificates` directory.

## Refresh (`-r`, `--refresh`)
Force a refresh of the package index before the server starts. This is different than the `refresh` command, because the `refresh` command refreshes the index and exits.

## Root Directory (`-d`, `--root-dir`)
Specify the root directory to set up the armory in (or the root directory of an existing armory). You can use any supported storage provider to back the root directory. For root directories on a locally mounted filesystem:
```
./armory-server -d /path/to/directory
```
For S3:
```
./armory-server -d s3://my-bucket/
```

## Signing Provider (`-g`, `--signing-provider`) and Signing Provider Options (`-n`, `--signing-provider-options`)
Supply the name of a supported signing provider. For each signing provider, options can be specified. If necessary options are not supplied, the server will ask for them or get them from the configuration file, if available.

Options are provided as key-value pairs with commas separating the key-value pairs in the format: `key1=value1,key2=value2,key3=value3` and so on. Keys are case-sensitive.

The options for each signing provider are:

<table>
<thead>
  <tr>
    <th colspan="3">

AWS / Secrets Manager Signing Provider (`aws`)</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>

`secret-name`
</td>
    <td>The name of the signing key in AWS Secrets Manager</td>
    <td></td>
  </tr>
  <tr>
    <td>

`region`</td>
    <td>The region where the signing key is stored in AWS Secrets Manager.</td>
    <td>See the list of regions <a href="https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/">here</a></td>
  </tr>
  <tr>
    <th colspan="3">

External Signing Provider (`external`)</th>
  </tr>
  <tr>
    <td>

`public-key`</td>
    <td>The minisign public key corresponding to the private key used to sign packages and the index</td>
    <td>

Use armory-server's `genkey` command to generate a key</td>
  </tr>
  <tr>
    <th colspan="3">

Local Signing Provider (`local`)</th>
  </tr>
  <tr>
    <td>

`password`</td>
    <td>The password for the private key.</td>
    <td>

The private key is always stored in the root directory and is named `private.key`</td>
  </tr>
  <tr>
    <td>

`file`</td>
    <td>A path to a key to use. This is only required if you want to use a key that is not in the default location (`<root_directory>/private.key`).</td>
  <td>The path must be on a locally mounted filesystem.</td>
  </tr>
  <tr>
     <td>

`copy`</td>
     <td>Set this option to `yes` or `true` to copy the key specified by the `file` option to the storage provider, overwriting the existing key. This will require the package index to be refreshed.</td>
  <td></td>
  </tr>
  <tr>
    <th colspan="3">

Vault Signing Provider (`vault`)</th>
  </tr>
  <tr>
    <td>

`addr`</td>
    <td>The URL of the Vault</td>
    <td>

If using HTTPS and you need to supply a CA cert bundle, use the `ca-path` option to provide the file.</td>
  </tr>
  <tr>
    <td>

`app-role-path`</td>
    <td>

The app role path in the vault. Typically, this is `approle`, but if you set up a custom approle, specify that here.</td>
    <td></td>
  </tr>
  <tr>
    <td>

`roleID`</td>
    <td>The approle ID that has permission to access the signing key in the vault.</td>
    <td>This is a GUID</td>
  </tr>
  <tr>
    <td>

`secretID`</td>
    <td>The secret ID corresponding to the app role.</td>
    <td>This is a GUID</td>
  </tr>
  <tr>
    <td>

`key-path`</td>
    <td>The path to the signing key</td>
    <td>

The path has two components: the path of the secret itself and the name of the field whose value contains the key. The name of the field must be appended to the end of the path. For example, if the path to the key in the vault is<br> `secrets/armory/signingkey`, and the field is `key`, the path supplied to the provider would be `secrets/armory/signingkey/key`.</td>
  </tr>
  <tr>
    <td>

`ca-path`</td>
    <td>A path to the CA certificate bundle on the local machine</td>
    <td>The path provided must be to a locally mounted filesystem. This option does not support pulling the CA certificate bundle from an armory storage provider like S3.</td>
  </tr>
</tbody>
</table>

## Storage Provider (`-s`, `--storage-provider`) and Storage Provider Options (`-o`, `--storage-provider-options`)
Supply the name of the storage provider and any necessary options. Options are specified in the same way as they are for signing providers, as key-value pairs.

The options for the supported storage providers are:

<table>
<tbody>
  <tr>
    <th colspan="3">Global Options</th>
  </tr>
  <tr>
    <td>

`disable-refresh`</td>
    <td>Auto refresh is enabled by default, but if you would like to disable it, set this option to `true` or `yes`.</td>
    <td></td>
  </tr>
  <tr>
    <th colspan="3">

AWS / S3 Storage Provider (`s3`)</th>
  </tr>
  <tr>
    <td>

`bucket`</td>
    <td>The name of the bucket to store armory data in. General purpose buckets are supported, directory buckets are not.</td>
    <td>More information about necessary permissions are in the documentation for storage providers.</td>
  </tr>
  <tr>
    <td>

`directory`</td>
    <td>An optional prefix to use when storing armory data in the bucket.</td>
    <td></td>
  </tr>
  <tr>
    <td>

`region`</td>
    <td>Region that the bucket was created in</td>
    <td>See the list of regions <a href="https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/">here</a></td>
  </tr>
  <tr>
    <th colspan="3">

Local Storage Provider (`local`)</th>
  </tr>
  <tr>
    <td>

`path`</td>
    <td>The path on a locally mounted filesystem to store armory data in.</td>
    <td>The directory must be writable.</td>
  </tr>
</tbody>
</table>

## Update (`-u`, `--update`)
Updates the configuration file in the armory root directory based on the current configuration of the server from command line options and environment variables.

# `genkey` command
Use the `genkey` command to generate package signing keys which you can then upload to a signing provider. The options for the `genkey` command are:
```
  -f, --file string   Path to output key
  -h, --help          help for genkey
  -p, --password      Prompt for password for generated key
```

Note that passwords are not supported for AWS and Vault signing providers. If you encrypt the key with a password and use it with those providers, signing will not work.

Here is an example run:
```
./armory-server genkey

[*] Package signing key successfully generated:
Public key:
RWRbaXxQ9ZUcvpDbaTty5hTcq+R/TGH9sGVwiZ7mdPnIshrdOpqnOyYe

Private key:
untrusted comment: minisign encrypted secret key
RWRTY0IyGYO6PgwQyhO3BBWFWjDJS1+6jJ0l+/B2iA2yovTBT8MAAAACAAAAAAAAAEAAAAAApAX+w6Xv2731CIbFla0HKD7LhRi2WHvfPHrZ+PQ+k+3aIrkOLWX4rY8xXSQbDVuXUyaYnYG5vFoOsrRr+JaINjn9ciLiHLltT49TV39KmPKRdOmJCdewA1ldUoUnSaT+EULE1Kv3m8U=
```

The public key can be provided to clients and other instances of the armory server that serve packages signed with the corresponding private key. The entire private key including the line starting with `untrusted comment` must be uploaded to the signing provider.

# Signing Command (`sign`)
The signing command can be used to sign a package or package index without starting the server. A typical use case would be for keeping the signing key offline and serving packages using an instance of the server that does not sign packages. The signing command has two subcommands, `index` and `package`. For both commands, you can specify the password through a prompt with `-p` / `--password` or through a file on a locally mounted filesystem through the `-a` or `--password-file` option.

The `index` subcommand is the same as the `refresh` command.

The `package` subcommand requires a file to sign and a configuration file for the armory that will be serving the package. If you need to provide options for the storage provider that the configuration file is on, you can use the `-o` / `--storage-provider-options` flag to do that.

If the configuration specifies that an external signing provider, you must specify an alternate signing provider using the command line or environment variables.

# Refresh Command (`refresh`)
The `refresh` command looks through the packages and bundles and refreshes the index. The `refresh` command has familiar flags:
```
  -c, --config string                             Config file path
  -h, --help                                      help for refresh
  -p, --password                                  Prompt for password for the signing key
  -a, --password-file string                      Path to a file containing the password
  -o, --storage-provider-options stringToString   Options for the storage provider specified as KEY1=VALUE1,KEY2=VALUE2... (default [])
```
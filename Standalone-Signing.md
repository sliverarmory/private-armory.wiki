# Introduction
If you would like to split the signing and serving of packages, you can do so by utilizing the application's standalone signing capability. This could be useful if you want to keep the signing key private from the environment serving the packages. Packages can be signed, and package indexes can be generated and signed. Both types of signing operations require a server configuration file because information from the configuration file, such as the package URL, is necessary to populate the index or put the package file in the correct place.

The private key can be supplied in two ways:

* Through the `ARMORY_SIGNING_KEY` environment variable
* By providing the path to the private key on a supported storage provider either through the configuration file, via the command line, or environment variables.

One of these is required.

The password for the private key can be supplied in three ways:

* Through the `ARMORY_SIGNING_KEY_PASSWORD` environment variable
* By the providing the path to a file containing the password via the command line using the `--password-file` / `-a` option
* By entering the password interactively using the `--password` / `-p` option

One of these is required if the password is not blank.

# Signing Packages
Packages are signed using the `sign package` command:
```
Sign a package

Usage:
  armory-server sign package [flags]

Flags:
  -c, --config string   Path to a configuration file for the armory (required)
  -f, --file string     Path to the package to sign (required)
  -h, --help            help for package

Global Flags:
  -P, --password                                  Prompt for password for the signing key
  -a, --password-file string                      Path to a file containing the password
  -g, --signing-provider string                   Signing provider name (supported providers: local, aws, vault, external)
  -n, --signing-provider-options stringToString   Options for the signing key provider specified as KEY1=VALUE1,KEY2=VALUE2... (default [])
  -s, --storage-provider string                   Storage provider name (supported providers: local, s3)
  -o, --storage-provider-options stringToString   Options for the storage provider specified as KEY1=VALUE1,KEY2=VALUE2... (default [])
```

The package will be copied to the appropriate directory in the armory root, and its signature will be copied to the armory root's package signature directory.

# Signing the Index
Use the `sign index` command to generate and sign the package index.
```
Sign a package index

Usage:
  armory-server sign index [flags]

Flags:
  -c, --config string   Path to a configuration file for the armory (required)
  -h, --help            help for index

Global Flags:
  -P, --password                                  Prompt for password for the signing key
  -a, --password-file string                      Path to a file containing the password
  -g, --signing-provider string                   Signing provider name (supported providers: local, aws, vault, external)
  -n, --signing-provider-options stringToString   Options for the signing key provider specified as KEY1=VALUE1,KEY2=VALUE2... (default [])
  -s, --storage-provider string                   Storage provider name (supported providers: local, s3)
  -o, --storage-provider-options stringToString   Options for the storage provider specified as KEY1=VALUE1,KEY2=VALUE2... (default [])
```

The refreshed index is based on the packages in the armory root (specifically in the `extensions` and `aliases` directories), and the index and its signature are placed in the armory root after the operation is complete.
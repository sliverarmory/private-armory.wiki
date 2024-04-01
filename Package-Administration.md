# Introduction
Packages can be administered by directly manipulating the package directories on the filesystem or through the API. When changes are made through the filesystem or API, the package index automatically refreshes if the backend supports it.

# Administration Through the Filesystem
Add, change, or delete packages from the `aliases` and `extensions` folders in the armory root, and changes will take effect immediately if automatic refreshing is enabled for the selected storage backend.

# Administration Through the API
On initial setup, an admin token is generated and displayed to the user. This admin token is required to administer packages through the API. The requested operation is specified through the use of HTTP methods corresponding to the operation. The URL takes the same form as accessing package metadata. Package administration through the API is disabled if the server is using the external signing provider because without access to the private key, the application cannot sign packages or the index.

For adding or modifying packages, the body of the request must be the tar-gzipped archive containing the package. The URL depends on the type of package. For aliases, the URL will look like this:
```
https://my-awesome-armory.com/armory/aliases/<alias_name>
```
Similarly, for extensions, the URL will look like this:
```
https://my-awesome-armory.com/armory/extensions/<extension_name>
```

## Adding Packages
Use the HTTP `PUT` method to add new packages. 

For example, using `curl`:
```
# PUT is implied when using -T
curl -H 'Authorization: <admin_token>' -T my_extension.tar.gz https://my-awesome-armory.com/armory/extensions/my_extension
```

## Modifying Packages
Use the HTTP `PATCH` method to modify existing packages. If the package does not exist, it will be created.

For example, using `curl`:
```
curl -H 'Authorization: <admin_token>' -X PATCH -T my_alias_v2.tar.gz https://my-awesome-armory.com/armory/aliases/my_alias
```

## Deleting Packages
Use the HTTP `DELETE` method to delete a package.

For example, using `curl`:
```
curl -H 'Authorization: <admin_token>' -X DELETE https://my-awesome-armory.com/armory/aliases/my_terrible_alias
```
# Introduction
The armory can be hosted through a Docker container and managed with Docker Compose. You can also use Podman and Podman Compose to run the armory container.

## Building the Container
There are no necessary edits to the Dockerfile to get started with the armory. There are options in the `docker-compose.yml` file you may want to change before building the container. The provided `docker-compose.yml` file looks like this:
```yaml
version: "3.9"

services:
  armory:
    build: .
    ports:
      - "8888:8888"
    volumes:
      - ./armory-data:/data/armory-data:rw
      #- ./armory.key:/data/armory-data/certificates/armory.key
      #- ./armory.crt:/data/armory-data/certificates/armory.crt
      #- ./armory-vault-ca.pem:/data/armory-data/certificates/armory-vault-ca.pem
    env_file:
      - ./armory.env
```

The parts you may want to edit are:
<table>
<tr>
<td>

**Field**
</td>
<td>

**Description**
</td>
</tr>
<tr>
<td>

`ports`
</td>
<td>

Sets up a port forward from the host to the container. The port on the left side of the colon will be the port that is opened on the host for traffic to be forwarded to the armory running in the container on the port on the right side of the colon. If you edit the port on the right side of the colon, you will need to update the `ARMORY_PORT` value in the environment file (discussed below).
</td>
</tr>
<tr>
<td>

`volumes`
</td>
<td>

**Do not edit the values on the right side of the colon. If you do, the container will not run properly.**

There are four volumes for the armory:

1. Armory Data:
`./armory-data:/data/armory-data:rw`

This is where all of the data for the armory will be stored, including the configuration and the packages hosted by the armory.

2. Armory TLS Private Key
`./armory.key:/data/armory-data/certificates/armory.key`

This is the private key part of the certificate used to secure communications with clients over TLS. Uncomment this line and edit the left side as necessary to include the key in the container. If you want to supply this file after the container is built or change it afterwards, you can place the private key file in `<armory-root>/certificates/armory.key`. You do not need to uncomment this line if you place the key in the armory root.

On initial setup, if you do not uncomment this line and edit as appropriate and you enable TLS through the `ARMORY_TLS_ENABLED` environment variable, the container will not start.

3. Armory TLS Certificate
`./armory.crt:/data/armory-data/certificates/armory.crt`

This is the public key part of the certificate used to secure communications with clients over TLS. Uncomment this line and edit the left side as necessary to include the key in the container. If you want to supply this file after the container is built or change it afterwards, you can place the certificate file in `<armory-root>/certificates/armory.crt`. You do not need to uncomment this line if you place the key in the armory root.

On initial setup, if you do not uncomment this line and edit as appropriate and you enable TLS through the `ARMORY_TLS_ENABLED` environment variable, the container will not start.

4. Vault CA Certificate Bundle
`./armory-vault-ca.pem:/data/armory-data/certificates/armory-vault-ca.pem`

If you are using the `vault` signing key provider and your vault requires a TLS connection that uses self-signed certificates (or certificates signed by a CA not installed on your system), uncomment this line in the `volumes` configuration and make sure the file on the left side of the colon contains the CA PEM file for the CA that signed the TLS certificates for the Vault.
</td>
</tr>

<tr>
<td>

`env_file`
</td>
<td>

This file contains the configuration parameters for the armory that will be passed as environment variables to the container. The environment variables are specified as:
```
<VARIABLE_NAME>=<VARIABLE_VALUE>
```
For example:
```
ARMORY_PORT=8888
```

**These variables are required for the container to run properly.** The provided `armory.env` file describes each of the variables.
</td>
</tr>
</table>

Once you have the options set in the Docker Compose file to your liking, you can build and start the container using `docker-compose` or `podman-compose`:
```bash
# The command is the same for podman-compose
docker-compose -f docker-compose.yml up
```

For the initial run of the container, you should not run the `up` command with the detach flag (`-d`) because important information needed to configure clients is output to the screen on initial run. After you have that information, subsequent runs of the container can run detached.
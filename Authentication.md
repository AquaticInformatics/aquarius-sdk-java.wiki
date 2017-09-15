An authenticated client is created by passing a server name and credentials to the `AquariusClient AquariusClient.createConnectedClient(server, user, password)` static method.

```Java
try (AquariusClient client = AquariusClient.createConnectedClient("myserver", "myuser", "mypassword")) {
    // Make AQTS public API requests here
}
```

The `AquariusClient` class implements `AutoCloseable`, so wrapping it in a `try(...)` with-resources statement is the preferred method to ensure proper resource handling. The authenticated session will be deleted by a `POST /session` request when the `close()` method is invoked.

If the supplied credentials are not valid, the `createConnectedClient()` method will throw a `WebServiceException` exception.

### Hostname format
The `hostname` string parameter of the `createConnectedClient()` method accepts a variety of string formats to specify the AQTS server.
- Supports `http://` and `https://` URL schemes. If no URL scheme is specified, `http://` is used.
- Supports dns names, IPv4, or IPv6 addresses.

The above rules mean that the `"myserver"` and `"http://myserver"` string values are functionally-equivalent `hostname` parameters values.

### Password encryption

TODO: Have the `CreateConnectedClient()` method encrypt the password using the AQTS server's public key before POSTing the authentication request. The .NET SDK is currently doing this encryption.

While this will prevent the password from being transmitted in plain text over an HTTP connection, the POST request itself is still vulnerable to a replay-attack.

When security is important to your deployment, please install a TLS certificate on your AQTS server and use HTTPS connections to secure all the API traffic.

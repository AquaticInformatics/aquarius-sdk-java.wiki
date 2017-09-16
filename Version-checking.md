The [AquariusServerVersion](https://github.com/AquaticInformatics/aquarius-sdk-java/blob/develop/src/main/java/com/aquaticinformatics/aquarius/sdk/AquariusServerVersion.java) class includes the `IsLessThan(AquariusServerVersion other)` and `Compare(AquariusServerVersion other)` predicate methods to quickly compare version numbers correctly to determine if a specific version is older or newer.

If your integration needs to adapt its behaviour based on the server version, this class can sometimes help you work around release-specific quirks.

```java
// Eg. Assume that AQTS 2017.3 introduced a new Foo operation on the Publish API
private static final AquariusServerVersion FooApiExistsVersion
                                              = AquariusServerVersion.Create("17.3");
...
if (client.ServerVersion.IsLessThan(FooApiExistsVersion)) {
    // We know we're talking to an older AQTS, which won't have the new API, so don't even try to send the request
    return;
}

// The request should be valid, so go ahead and issue it
FooResponse response = new client.Publish.Get(new FooRequest());
```

### Version comparison rules

Version comparison is quite as simple as comparing version strings lexicographically. "3.5" needs to be considered earlier than "17.1.56".

```java
String serverVersion = "3.5";
String myVersion = "17.1.56";

if (serverVersion< myVersion) { // Wrong! String sort-order yields incorrect results
    System.out.println("Old server version detected!");
} else {
    System.out.println("New server version detected!");
}
```

The above code will do the wrong thing for many types of comparisons.

The [`AquariusServerVersion.Create(String apiVersion)`](https://github.com/AquaticInformatics/aquarius-sdk-java/blob/develop/src/main/java/com/aquaticinformatics/aquarius/sdk/AquariusServerVersion.java#L10) method takes a dotted-version-string and populates some internal fields to enable efficient comparison:
- Split the string on `'.'` boundaries into version components
- Parse each component as an integer
- Adjust the first component (the "major" version) to reflect the 20XX.Y.Z naming convention for new AQTS server releases

There is also a `toString()` method which recomposes the parsed version into string form again.

```java
System.out.println(AquariusServerVersion.Create("17.1.56")"); // Outputs: 2017.1.56
```

All of this logic is verified by the [unit test class](https://github.com/AquaticInformatics/aquarius-sdk-java/blob/develop/src/test/java/com/aquaticinformatics/aquarius/sdk/AquariusServerVersionTest.java), so you can have confidence that the `IsLessThan()` and `Compare()` predicates behave as expected.
The Publish API Reference Guide describes a "changes since" pattern available for locations, time-series, rating-models, and field-visits. Browse to the Publish endpoint on your AQTS server to read the detailed online documentation for this feature.

### Changes-since concept
The idea behind the "changes since" pattern is to enable multiple clients to synchronize their state with the state of the AQTS server, without requiring AQTS to store any extra per-client information.

Instead, a client that wants to keep in sync with AQTS is required to perform these steps:
1. Persist a "Token" value, a timestamp property available on many Publish response DTOs as `NextToken`.
1. On the next request from AQTS, set the `ChangesSinceToken` request property to the persisted token value from the previous call. AQTS will only respond with changes that occurred since the token.
1. The client processes all the changes in the response however it needs to
1. Finally, update the persisted "token" value with the `response.NextToken` received in step 2.

If an error/exception occurs on the client during step 3, that's OK, since the client's persisted token has not yet been updated. The next time the client runs its synchronization step, it will simply supply the AQTS with a ChangesSinceToken value from the last previously successful sequence. No changed data will be skipped.

### monitorTimeSeries()

The `monitorTimeSeries()` method below will monitor a time-series for changes, and log any newly changed points as they are detected.

Basic logic:
- Use the [getTimeSeriesUniqueId()](./Finding-the-unique-ID-of-a-time-series#gettimeseriesuniqueid) example method to the get the unique ID of the target time-series
- Just persist a "changes since token" in memory (start from 2 hours ago)
- Loop:
  - Issue a `GET /GetTimeSeriesUniqueIdList` request for the location that owns the time-series, adding the persisted token as the `ChangesSinceToken` value
  - Search the results for target time-series unique ID.
  - If the target time-series changed, issue a `GET /TimeSeriesCorrectedData` request to read/print the changed points
  - Sleep for minute
- Throw an exception when something goes wrong

```java
import com.aquaticinformatics.aquarius.sdk.timeseries.AquariusClient;
import com.aquaticinformatics.aquarius.sdk.timeseries.servicemodels.Publish.*;
import net.servicestack.func.Func;

import java.time.Duration;
import java.time.Instant;
import java.time.temporal.ChronoUnit;
import java.util.ArrayList;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

private AquariusClient _client;

public void monitorTimeSeries(String timeSeriesIdentifier) throws InterruptedException {
    String uniqueId = getTimeSeriesUniqueId(timeSeriesIdentifier);
    String locationIdentifier = parseLocationIdentifier(timeSeriesIdentifier);

    Instant changesSinceTime = Instant.now().minus(2, ChronoUnit.HOURS);
    Duration pollInterval = Duration.ofSeconds(2);

    while (true) {
        System.out.format("Polling for changes to '%s' since %s ...\n", timeSeriesIdentifier, changesSinceTime.toString());

        TimeSeriesUniqueIdListServiceResponse response = _client.Publish.get(new TimeSeriesUniqueIdListServiceRequest()
                .setLocationIdentifier(locationIdentifier)
                .setChangesSinceToken(changesSinceTime));

        Instant nextToken = response.NextToken != null
                ? response.NextToken
                : Instant.now().minus(1, ChronoUnit.HOURS);
        changesSinceTime = nextToken;

        if (response.TokenExpired != null && response.TokenExpired) {
            System.out.format("The changes since token expired. Some data may have been missed. Resetting to '%s'\n", response.NextToken.toString());
            continue;
        }

        TimeSeriesUniqueIds targetTimeSeries = Func.first(response.TimeSeriesUniqueIds, t -> t.UniqueId.equals(uniqueId));

        if (targetTimeSeries != null && targetTimeSeries.FirstPointChanged != null) {
            ArrayList<TimeSeriesPoint> changedPoints = _client.Publish.get(new TimeSeriesDataCorrectedServiceRequest()
                    .setTimeSeriesUniqueId(uniqueId)
                    .setQueryFrom(targetTimeSeries.FirstPointChanged)
                    .setGetParts("PointsOnly"))
                    .Points;

            for (TimeSeriesPoint point:changedPoints) {
                System.out.format("%s => %f\n", point.Timestamp.DateTimeOffset, point.Value.Numeric);
            }
        }

        System.out.format("Sleeping for %s ...\n", pollInterval.toString());
        Thread.sleep(pollInterval.toMillis());
    }
}

private String getTimeSeriesUniqueId(String timeSeriesIdentifier) {

    if (DOT_NET_GUID_REGEX.matcher(timeSeriesIdentifier).matches())
        return timeSeriesIdentifier;

    String locationIdentifier = parseLocationIdentifier(timeSeriesIdentifier);

    TimeSeriesDescriptionListServiceResponse response = _client.Publish.get(new TimeSeriesDescriptionServiceRequest()
            .setLocationIdentifier(locationIdentifier));

    TimeSeriesDescription timeSeriesDescription = Func.first(
            response.TimeSeriesDescriptions,
            t -> t.Identifier.equals(timeSeriesIdentifier));

    if (timeSeriesDescription == null)
        throw new IllegalArgumentException("Can't find '" + timeSeriesIdentifier + "' at location '"+ locationIdentifier + "'");

    return timeSeriesDescription.UniqueId;
}

private String parseLocationIdentifier(String timeSeriesIdentifier) {

    Matcher matcher = IDENTIFIER_REGEX.matcher(timeSeriesIdentifier);

    if (!matcher.matches())
        throw new IllegalArgumentException("Can't parse '" + timeSeriesIdentifier + "' as time-series identifier. Expecting <Parameter>.<Label>@<Location");

    return matcher.group("location");
}

// AQTS GUIDs are serialized in "N" format: 32 hex characters with no dashes or braces
private static final Pattern DOT_NET_GUID_REGEX = Pattern.compile("^[0-9a-f]{32}$", Pattern.CASE_INSENSITIVE);

private static final Pattern IDENTIFIER_REGEX = Pattern.compile("^(?<parameter>[^.]+)\\.(?<label>[^@]+)@(?<location>.*)$");
```

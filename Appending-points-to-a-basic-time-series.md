Uses the Acquisition API to queue up an append request job and poll the server until the append completes.

### appendPoints()

The `appendPoints()` method below will append points to a time-series and wait for the points to be appended.

Basic logic:
- Use the [getTimeSeriesUniqueId()](./Finding-the-unique-ID-of-a-time-series#gettimeseriesuniqueid) example method to the get the unique ID of the target time-series
- Create a "fake" list of single point in time. Here we use March 22nd, World Water Day.
- Use the `pollUntilComplete()` method to efficiently queue the job and poll until it completes.
- Throw an exception when something goes wrong

```java
import com.aquaticinformatics.aquarius.sdk.timeseries.AquariusClient;
import com.aquaticinformatics.aquarius.sdk.timeseries.servicemodels.Acquisition.*;
import com.aquaticinformatics.aquarius.sdk.timeseries.servicemodels.Publish;
import net.servicestack.func.Func;

import java.time.Duration;
import java.time.Instant;
import java.util.ArrayList;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

private AquariusClient _client;

public void appendPoints(String timeSeriesIdentifier) throws InterruptedException {
    String uniqueId = getTimeSeriesUniqueId(timeSeriesIdentifier);

    // World Water Day is March 22nd of every year. 2017 was the 24th celebration
    ArrayList<TimeSeriesPoint> points = new ArrayList<>();
    points.add(new TimeSeriesPoint()
            .setTime(Instant.parse("2017-03-22T00:00:00Z"))
            .setValue(24.0));

    AppendResponse appendResponse = _client.Acquisition.post(new PostTimeSeriesAppend()
            .setUniqueId(uniqueId)
            .setPoints(points));

    Instant pollStart = Instant.now();
    TimeSeriesAppendStatus pollResponse = pollUntilComplete(appendResponse.AppendRequestIdentifier);

    Duration elapsed = Duration.between(pollStart, Instant.now());

    System.out.format("Appended %d points (deleting %d points) in %s\n", pollResponse.NumberOfPointsAppended, pollResponse.NumberOfPointsDeleted, elapsed.toString());
}

private TimeSeriesAppendStatus pollUntilComplete(String appendRequestIdentifier) throws InterruptedException {
    TimeSeriesAppendStatus pollResponse = null;

    // Start polling AQTS quickly
    int pollDelayMilliseconds = 50;

    while(true) {
        pollResponse = _client.Acquisition.get(new GetTimeSeriesAppendStatus()
                .setAppendRequestIdentifier(appendRequestIdentifier));

        if (pollResponse.AppendStatus != AppendStatusCode.Pending)
            break;

        Thread.sleep(pollDelayMilliseconds);

        // Double the next poll interval, limiting to 20 seconds
        pollDelayMilliseconds = Math.min(pollDelayMilliseconds * 2, 20_000);
    }

    if (pollResponse.AppendStatus != AppendStatusCode.Completed)
        throw new UnsupportedOperationException("Unexpected append status=" + pollResponse.AppendStatus);

    return pollResponse;
}

private String getTimeSeriesUniqueId(String timeSeriesIdentifier) {

    if (DOT_NET_GUID_REGEX.matcher(timeSeriesIdentifier).matches())
        return timeSeriesIdentifier;

    String locationIdentifier = parseLocationIdentifier(timeSeriesIdentifier);

    Publish.TimeSeriesDescriptionListServiceResponse response = _client.Publish.get(new Publish.TimeSeriesDescriptionServiceRequest()
            .setLocationIdentifier(locationIdentifier));

    Publish.TimeSeriesDescription timeSeriesDescription = Func.first(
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

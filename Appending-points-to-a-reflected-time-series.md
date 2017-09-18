Appending points to a reflected time-series is very similar to [appending points to a basic time-series](./Appending-points-to-a-basic-time-series), with the following additions:

- The `Points` request parameter is a collection of `ReflectedTimeSeriesPoint` objects, instead of `TimeSeriesPoint` objects.
- The `TimeRange` request parameter **is required**, to define the `Interval` being replaced.
- All the points in the `Points` request parameter must be within the `TimeRange` value, or the request will be rejected.
- All existing points contained within the interval will be replaced by the `Points` being appended.
- Reflected points have an optional `GradeCode` property
- Reflected points have an optional `Qualifiers` property

### Remember: `TimeRange.End` is the first time outside the time range!

`TimeRange.Start` <= `Points` < `TimeRange.End`

The `TimeRange` property is a [NodaTime.Interval](http://nodatime.org/1.3.x/api/NodaTime.Interval.html) value, which is defined as including the `Start` instant, **but excluding the `End` instant.**

```java
// World Water Day is March 22nd of every year. 2017 was the 24th celebration
// Append two "World Water Day" points, one from 2016 and one from 2017
ArrayList<ReflectedTimeSeriesPoint> points = new ArrayList<>();
points.add((ReflectedTimeSeriesPoint)new ReflectedTimeSeriesPoint()
        .setTime(Instant.parse("2016-03-22T00:00:00Z"))
        .setValue(23.0));
points.add((ReflectedTimeSeriesPoint)new ReflectedTimeSeriesPoint()
        .setTime(Instant.parse("2017-03-22T00:00:00Z"))
        .setValue(24.0));

Interval timeRange = new Interval();
timeRange.Start = Func.first(points).Time;
timeRange.End = Func.last(points).Time;

AppendResponse appendResponse = _client.Acquisition.post(new PostReflectedTimeSeries()
        .setUniqueId(uniqueId)
        .setPoints(points)
        .setTimeRange(timeRange)); // This request will throw a 4xx error
```

Setting an incorrect `TimeRange.End` value is a very common mistake made when appending to reflected time-series.

The above code looks like it should append a two points to the reflected time-series. But the request fails with a `400` error status, with a message of `The input data contains points outside of the target time range`.

The solution is to add one system tick (100 nano seconds) to the `TimeRange.End` value, so that all the `Points` are completely within the `TimeRange`.

```java
Interval timeRange = new Interval();
timeRange.Start = Func.first(points).Time;
timeRange.End = Func.last(points).Time.plusNanos(100); // Now the End value is one Instant beyond the last point
```

### Replacing all subsequent points

```java
Interval timeRange = new Interval();
timeRange.Start = Func.first(points).Time;
timeRange.End = Instant.MAX;
```

Use the `Instant.MAX` constant to specify the end of time.

### Replacing all existing points

```java
Interval timeRange = new Interval();
timeRange.Start = Instant.MIN;
timeRange.End = Instant.MAX;
```

Use the `Instant.MIN` constant to specify the beginning of time.

## appendReflectedPoints()

The `appendReflectedPoints()` method below will append two points to a reflected time-series, replacing any existing points that lie between the points.

```java
import com.aquaticinformatics.aquarius.sdk.timeseries.AquariusClient;
import com.aquaticinformatics.aquarius.sdk.timeseries.servicemodels.Acquisition.*;
import com.aquaticinformatics.aquarius.sdk.timeseries.servicemodels.Interval;
import com.aquaticinformatics.aquarius.sdk.timeseries.servicemodels.Publish;
import net.servicestack.func.Func;

import java.time.Duration;
import java.time.Instant;
import java.util.ArrayList;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

private AquariusClient _client;

public void appendReflectedPoints(String timeSeriesIdentifier) throws InterruptedException {
    String uniqueId = getTimeSeriesUniqueId(timeSeriesIdentifier);

    // World Water Day is March 22nd of every year. 2017 was the 24th celebration
    // Append two "World Water Day" points, one from 2016 and one from 2017
    ArrayList<ReflectedTimeSeriesPoint> points = new ArrayList<>();
    points.add((ReflectedTimeSeriesPoint)new ReflectedTimeSeriesPoint()
            .setTime(Instant.parse("2016-03-22T00:00:00Z"))
            .setValue(23.0));
    points.add((ReflectedTimeSeriesPoint)new ReflectedTimeSeriesPoint()
            .setTime(Instant.parse("2017-03-22T00:00:00Z"))
            .setValue(24.0));
    
    Interval timeRange = new Interval();
    timeRange.Start = Func.first(points).Time;
    timeRange.End = Func.last(points).Time.plusNanos(100);
    
    AppendResponse appendResponse = _client.Acquisition.post(new PostReflectedTimeSeries()
            .setUniqueId(uniqueId)
            .setPoints(points)
            .setTimeRange(timeRange));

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
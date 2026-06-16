# NiFi Advanced Intern Exercises

This project contains my advanced Apache NiFi intern exercises using the USGS Earthquake API.

The goal of this project was to build a real data pipeline that gets earthquake data from an API, transforms it, extracts useful fields, and writes the final output to HDFS.

## API Used

USGS Earthquake API:

```text
https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson
```

## Tools Used

* Apache NiFi
* HDFS
* Hue
* Groovy
* JSON

## What I Did

In this project, I built a NiFi flow that pulls earthquake data from the USGS API and processes it step by step. I used NiFi processors to call the API, transform the JSON response, extract event fields, remove duplicates, handle incremental loading, partition the data by date and hour, and write the results to HDFS.

I also added backfill handling so missing days can be ingested after a restart, and error handling so failed API requests are retried and stored with failure metadata.

## Main Processors Used

* GenerateFlowFile
* UpdateAttribute
* InvokeHTTP
* ExecuteScript
* SplitText
* EvaluateJsonPath
* DetectDuplicate
* RetryFlowFile
* PutHDFS

## Exercises Covered

1. Raw ingestion
2. API response handling
3. Data transformation
4. Deduplication
5. Incremental load
6. Event extraction
7. Time partitioning
8. Backfill handling
9. Idempotency
10. Error handling
11. Capstone flow

## Output Format

Each earthquake event was transformed into this format:

```json
{
  "event_id": "<id>",
  "magnitude": "<number>",
  "place": "<string>",
  "event_time": "<yyyy-MM-dd HH:mm:ss>",
  "longitude": "<number>",
  "latitude": "<number>",
  "depth": "<number>",
  "dt": "<yyyy-MM-dd>"
}
```

## HDFS Output Folders

The pipeline writes data into HDFS folders such as:

```text
/project/nifi_advanced/earthquakes/events
/project/nifi_advanced/earthquakes/events_backfill
/project/nifi_advanced/earthquakes/events_dedup
/project/nifi_advanced/earthquakes/failures
```

## Project Files

This repository includes:

* NiFi template file
* Output sample files
* Screenshots for each exercise
* README explanation

## Final Result

By the end of the project, I had a complete NiFi pipeline that creates clean, deduplicated, partitioned earthquake data in HDFS. The flow also supports backfill, idempotency, and error handling with retries.

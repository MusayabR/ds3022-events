# Badge reader events from S3 to Lambda to DynamoDB

Author: Musayab N. Razaq (jwq8pf)

DS 3022 Data Project 4, Fall 2026

## How to run

I tested this on a Mac with Python 3.12.

First clone the repository and set up the virtual environment.

    git clone https://github.com/MusayabR/ds3022-events.git
    cd ds3022-events
    python3.12 -m venv .venv
    source .venv/bin/activate
    python -m pip install boto3 "moto[server]" chalice pytest requests

Then open four terminals. In each one, go to ds3022-events and activate the virtual environment first.

Terminal 1 is the emulator. Leave it running.

    moto_server -p 9324

Terminal 2 is the work terminal. It creates the stack. You should see CREATE_COMPLETE.

    cd project4
    python kit/stack.py create

Terminal 3 is the Lambda terminal. Start it after the stack. Leave it running.

    cd project4
    python kit/local_lambda.py

Terminal 4 is the API terminal. Leave it running.

    cd project4/access-events
    chalice local --stage local --port 8000

Back in terminal 2, upload some files and run the check and the tests.

    python kit/doors.py normal
    python kit/check_project.py
    cd access-events
    python -m pytest -q
    cd ..

The Lambda terminal should print a REPORT line with status ok for each file. The check should show every live check as OK. The tests should say 14 passed.

The emulator forgets everything when it stops. After a restart, run python kit/stack.py create again and restart terminal 3.

## Architecture

    kit/doors.py (the badge readers)
      uploads a file to uploads/reader/time-id.json
    S3 bucket ds3022-access-events
      an ObjectCreated event for .json files starts the function
    on_file in app.py (kit/local_lambda.py plays Lambda)
      reads the file, checks rules R1 to R6, converts times to UTC
      writes 3 items per valid event
    DynamoDB tables access and file_log
    chalice local on port 8000 with 5 routes

    Error path:
    on_file raises an error
      the Lambda service tries again about 10 seconds later, 3 attempts in total
      after the third attempt the S3 event goes to access-file-dlq
      I fix the cause and run python kit/redrive.py --go
      the event goes back to the trigger and on_file runs again

Bad data does not take the error path. A file that is not JSON is logged as rejected. An event that breaks a rule is counted with a reason. In both cases the function returns normally.

## Data model

There is one table called access. Its keys are PK and SK. Each event is written three times, once for each question. There is also a table called file_log. Its key is file_key, so there is one row per file.

P1, building and day. The partition key is BLDG#B02#2026-12-02. The sort key is 2026-12-02T10:55:43Z#B02-15-20261202105543-2c0c. It is a Query on the partition key. The sort key keeps the events in time order.

P2, a user, newest first. The partition key is USER#agn4ko. The sort key is the same as in P1. It is a Query that reads backwards with ScanIndexForward=False and a Limit.

P3, one event. The partition key is EVENT#B02-15-20261202105543-2c0c. The sort key is EVENT. It is a GetItem.

After hours uses the P1 Query for that building and day. Then it keeps only granted events from 22:00 to 06:00 UTC.

This is one event from my own run. All three items carry these six fields.

    event_id B02-15-20261202105543-2c0c
    building_code B02
    building_door_id 15
    user_identity agn4ko
    access_time 2026-12-02T10:55:43Z
    result granted

## Design decisions

1. Keys. Each question has its own partition. P1 and P2 each read one partition with a Query. P3 is a single GetItem. Nothing needs a Scan. The sort key starts with the time, so the order comes for free. The event id at the end keeps two swipes in the same second apart. The cost is three writes per event. A file of 12 events in my C4 run meant 36 writes. I think that is worth it, because the security office waits on reads, not writes. The starting key was event_key in epoch seconds plus access_time. It did not include the building or the user. So P1 and P2 would need a Scan of the whole table. Two swipes at different doors in the same second would also get the same key. The second one would overwrite the first. I joined the project after Session 1, so I did not write my own design in class. I would have picked one item per event keyed by event_id, with two global secondary indexes. One index would be for building and day, the other for user and time. That is one write in my code, but DynamoDB still writes each index. So the cost is about the same, and index reads are only eventually consistent. The given design makes the three copies visible, which I find easier to reason about.

2. Hot partitions. At 08:30 on a Monday, most writes for the busiest building go to one partition. An example is BLDG#A01#2026-12-07. The user partitions are spread over many people. With 100 times more readers, I would split the building and day key into ten shards. The shard would come from a hash of the event id. P1 would then query all ten shards and merge them by sort key.

3. Idempotency. Two events are the same when they have the same event id and the same UTC time. The keys come only from the event. They never come from the file name or the arrival time. In C1 I uploaded the same file twice. The three items per event got the same keys and were overwritten. The file_log row was replaced, because it is keyed by file name. B02 stayed at 24 events and /files stayed at 11 rows. In a reader retry the file name is new. So file_log gets a new row, but the events are only overwritten. When an event appears twice in one file, the batch writer uses overwrite_by_pkeys on PK and SK. It keeps only the last copy. Without that, DynamoDB rejects the whole batch for duplicate keys.

4. Data errors and infrastructure errors. Bad data is recorded and the function returns. A file that is not JSON is caught around json.loads and logged as rejected. An event that breaks a rule is counted with a reason that starts with the rule number. In my run, the check file f4.json was not JSON. It was rejected on attempt 1 only. The check file f3.json was partial, with 6 valid and 6 rejected. Infrastructure problems raise, because there is no try around s3.get_object or the batch writer. In C4 the wrong table name gave ResourceNotFoundException. That happened at 13:03:18, 13:03:28 and 13:03:39. Then the function gave up and sent both files to the dead letter queue. Retrying bad data would give the same answer three times. A broken table name can be fixed, so a retry makes sense. Without the dead letter queue, both files and their 24 events would have been lost.

5. Time. Every access_time is converted to UTC in validate.to_utc. It is stored as YYYY-MM-DDTHH:MM:SSZ. That way day D and after hours mean the same thing for every reader. It also makes the text sort key sort correctly. An event at 2026-11-09T00:30:00+01:00 is stored as 2026-11-08T23:30:00Z. So it belongs to 8 November. A test checks this. A time with no zone is rejected under R5, because nobody can know which moment it is. The day in the building key comes from the event time, not the arrival time. So a late event from card C6 lands on the day it happened. No special code is needed.

## Chaos round

C1, the same file twice.

Prediction: I expected the B02 count to stay at the smae number, because the keys come only from the event. i expected /files to keep one row, with only processed_at changing. I also guessed the second REPORT would be a little faster because the function was already warm.

What I did: I ran doors.py normal with one file. The key was uploads/B02-34/20261202T115747-602b.json. It was building B02, 8 events, on 2026-12-02. Then I ran doors.py again with the same key.

Numbers before and after: B02 on 2026-12-02 went from 24 to 24. The rows in /files went from 11 to 11. The Lambda terminal showed two REPORT lines, at 12:57:47 and 12:59:09. Both said 8 stored, 0 rejected.

Explanation: model.items_for builds every key from the event itself. So the second run wrote the same keys and overwrote them. log_file writes the row under the same file_key. So that row was replaced with a new processed_at.

C4, broken config, dead letter queue, redrive.

Prediction: I expected multiple fialed attempts per file with a missing table error but both files in the dead letter queue, i also expected /files to stay at the same number of rows because log_file only runs after the write succeeded. 

What I did: I changed ACCESS_TABLE to acess in the local stage of .chalice/config.json. I restarted the Lambda terminal. I uploaded two files with doors.py normal. They were H08-64 and F06-23, with 12 events each. I ran redrive.py to see the queue. Then I fixed the name, restarted the Lambda terminal and ran redrive.py --go.

Numbers before and after: /files had 11 rows before. It still had 11 while the setting was broken. It had 13 after the redrive. The dead letter queue went from 0 to 2 and back to 0. The attempts were at 13:03:18, 13:03:28 and 13:03:39, then GAVE UP. After the fix, both files showed REPORT with status ok and valid 12 at 13:05:26.

Explanation: the batch writer in on_file raised ResourceNotFoundException. Nothing catches it, so the Lambda service retried. After three attempts it parked the S3 event in the queue. log_file runs after the writes, so no file_log row appeared until the redrive worked. Nothing was lost. Both files and all 24 events arrived after the redrive.

![Lambda terminal during card C4](docs/c4_redrive.png)

The first part of the run, with all the error lines, is in docs/c4_errors.png.

## API

These come from my running API. I cut the event lists down to one or two.

GET /buildings/B02/access?date=2026-12-02 returns 200.

    {"building_code": "B02", "date": "2026-12-02", "count": 24, "events": [
      {"event_id": "B02-15-20261202105543-2c0c", "building_code": "B02", "building_door_id": "15", "user_identity": "agn4ko", "access_time": "2026-12-02T10:55:43Z", "result": "granted"}, ...]}

GET /buildings/J10/access with no date returns 400.

    {"Code": "BadRequestError", "Message": "date=YYYY-MM-DD is required"}

GET /buildings/J10/after-hours?date=2026-11-02 returns 200.

    {"building_code": "J10", "date": "2026-11-02", "count": 2, "events": [
      {"event_id": "J10-11-20261102013000-c000", "building_code": "J10", "building_door_id": "11", "user_identity": "chk1a", "access_time": "2026-11-02T01:30:00Z", "result": "granted"},
      {"event_id": "J10-11-20261102231000-c009", "building_code": "J10", "building_door_id": "11", "user_identity": "chk1a", "access_time": "2026-11-02T23:10:00Z", "result": "granted"}]}

GET /users/chk1a/access?limit=3 returns 200, newest first.

    {"user_identity": "chk1a", "count": 3, "events": [
      {"event_id": "J10-11-20261102231000-c009", "building_code": "J10", "building_door_id": "11", "user_identity": "chk1a", "access_time": "2026-11-02T23:10:00Z", "result": "granted"}, ...]}

GET /events/B02-15-20261202105543-2c0c returns 200.

    {"event_id": "B02-15-20261202105543-2c0c", "building_code": "B02", "building_door_id": "15", "user_identity": "agn4ko", "access_time": "2026-12-02T10:55:43Z", "result": "granted"}

GET /events/NOPE returns 404.

    {"Code": "NotFoundError", "Message": "event NOPE not found"}

GET /files returns 200, newest first.

    [{"file_key": "check/A01-23/f2.json", "processed_at": "2026-12-02T12:12:12+00:00", "status": "ok", "valid": 8, "rejected": 0, "reasons": []}, ...]

## Tests

Run them from access-events with python -m pytest -q. The result is 14 passed. They run against moto in memory, so the four terminals are not needed.

test_rules has seven cases, one for each rule. R5 has two cases, a time in the future and a time with no zone. Each reason must start with its rule number.

test_same_file_twice_and_duplicate_inside_file covers idempotency. It sends the same file twice, an event twice in one file and a retry in a new file. The result must be 2 events and 2 file rows.

test_good_file_then_building_route checks P1. It must return 5 events in time order.

test_user_route_newest_first checks P2. With limit 2 it must return the two newest.

test_event_route_and_404 checks P3. A time of 00:30+01:00 must come back as 23:30Z the day before. An unknown id must give 404.

test_after_hours checks that only the granted event at 23:10 is returned.

test_broken_json_is_rejected_not_raised checks that a cut off file returns rejected instead of raising.

test_missing_date_is_400 checks that P1 without a date gives 400.

A test that fails on purpose. I put a hash sign in front of lines 30 and 31 of chalicelib/validate.py. Those two lines are the R3 check for the door number. Then I ran pytest -q. The result was 1 failed, 13 passed. The failing test was test_rules[change2-R3]. The message was AttributeError: 'NoneType' object has no attribute 'startswith'. Without the R3 check, door 7 passed and check returned no reason. I restored the file with git checkout. Then I ran the tests again and got 14 passed.

![check_project.py output](docs/check_project.png)

## Reflection

Before 19 November I thought a pipeline was something that keeps running. A script, a loop or a scheduled flow. Here nothing runs between files. The bucket event starts on_file. The function handles one file and stops. The platform handles the retries and the dead letter queue. That changed how I think about errors. Raising is right when the infrastructure fails. Catching is right only for bad data. I also learned to design DynamoDB keys from the questions first. The same keys gave me idempotency for free. In Project 2 my Prefect flow polled an SQS queue with a timeout and a stop rule. In Project 3 a producer streamed into Redpanda and a lander wrote Parquet files. I would use an orchestrated batch flow for a bounded job with ordered steps. I would use streaming for a constant, high volume feed. I would use this event driven style for files that arrive at random times. In that case, paying for an idle server makes no sense.

## Acknowledgements

I used Claude, It guided me through setting up the repository and the four terminals. It gave me the commands for C1, C4 and the failing test. I checked it by running every command myself. I compared every number here with my terminals and screenshots. I read the given code for each line it mentions. 



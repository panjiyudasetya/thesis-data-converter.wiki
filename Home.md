# Metabase Data Collection
## Description
This section describes the data that are collected from Metabase in more detail.

## Users
It contains the list of users who have social phobia and their therapists.

| Column | Description |
|---|---|
| `client_id` | Encrypted client ID who has social phobia |
| `therapist_id` | Encrypted therapist ID who is treating the client |
| `start_time` | The date of when the first treatment occurred |
| `end_time` | The date of when the last treatment occurred |
| `no_of_registrations` | Number of custom tracker's registrations |

## Communications
It contains the communication data that belongs to the user.

| Column | Description |
|---|---|
| `client_id` | Encrypted client ID who has social phobia |
| `start_time` | Date of when the communication is made |
| `call_made` | True if an audio/video call is made at least once a day |
| `chat_msg_sent` | True if the therapist sent chat messages at least once a day |

## Custom trackers
It contains the list of measurements of the social phobia belonging to the user.

| Column | Description |
|---|---|
| `client_id` | Encrypted client ID who has social phobia |
| `start_time` | Timestamp of when the tracker is registered |
| `name` | Name of the social phobia's trackers |
| `value` | Stringify JSON that represents the value of social phobia trackers |

The list of custom tracker names is described in the following table.

| Name | Description |
|---|---|
| `measure_worry` | Tracker to measure client's worries |
| `measure_avoidance` | Tracker to measure client's avoidances |
| `measure_safety_behaviour` | Tracker to measure client's safety behaviors |

## Diary entries
It contains the list of the dates when the user made diary entry registrations.

| Column | Description |
|---|---|
| `client_id` | Encrypted client ID who has social phobia |
| `start_time` | Timestamp of when diary entry is registered |

## Notifications
It contains the list of the notification dates when the reminder to fill in a thought record/diary entry is active.

| Column | Description |
|---|---|
| `client_id` | Encrypted client ID who has social phobia |
| `type` | Type of the notifications |
| `start_time` | Date of when the reminder notification is active |

The list of notification types is described in the following table.

| Type | Description |
|---|---|
| `gscheme_log` | Refers to reminder activation for thought record registration |
| `diary_entry_log` | Refers to reminder activation for diary entry registration |

## Planned events
It contains the list of the recurrent planned events that belong to the user.

| Column | Description |
|---|---|
| `id` | Encrypted planned event ID |
| `recurring_expression` | Stringify JSON that represents the recurrent rule of the planned event |
| `client_id` | Encrypted client ID who has social phobia |
| `created_at` | Date of when the planned event is created |
| `start_time` | Date of when the first recurrent planned event is scheduled |
| `end_time` | Date of when the last recurrent planned event is scheduled |
| `terminated_time` | Date of when the recurrent planned event is terminated |

## Planned events' reflections
It contains the list of the planned events' reflections that belong to the user.

| Column | Description |
|---|---|
| `status` | Completion status of the planned event |
| `planned_event_id` | Encrypted planned event ID |
| `start_time` | Date of the planned event |

## SMQ (Session Measurement Questionnaires)
It contains the list of the SMQ results that belong to the user.

| Column | Description |
|---|---|
| `client_id` | Encrypted client ID who has social phobia |
| `start_time` | Date of when the SMQ's result is submitted |
| `applicability` | Score for applicability of the treatment after a session. |
| `connection` | Score for the connections of a treatment. |
| `content` | Score for the treatment's contents during a session |
| `progress` | Score for the client's progress after the session |
| `way_of_working` | Score for the therapist's way of working during a session |
| `score` | SMQ's overall score |

## Therapy sessions
It contains the list of the dates when the therapy session occurred.

| Column | Description |
|---|---|
| `client_id` | Encrypted client ID who has social phobia |
| `start_time` | Date of when the therapy session occurred |

## Thought records
It contains the list of the dates when the user made thought record registrations.

| Column | Description |
|---|---|
| `client_id` | Encrypted client ID who has social phobia |
| `start_time` | Timestamp of when thought record is registered |
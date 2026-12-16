# Splunk_SA_CIM Tracking

This repo contains change tracking for Splunk_SA_CIM.
The official Splunk Provided app is located at https://splunkbase.splunk.com/app/1621.
The official Splunk Documentation is located at http://docs.splunk.com/Documentation/CIM/.

## Field Types

- Lookup
    - Provided to the data model via Lookup or other automatic method on the sourcetypes (assets and identities, etc)
- Calculated
    - `eval` calculation
- Passed
    - Extracted prior to the data model and passed into the model from a previous extraction

## Version 8.9.0

[Changes for 8.9.0 from 8.8.0](v8.8.0-v8.9.0-changes.md)

## Version 8.8.0

[Changes for 8.8.0 from 8.7.0](v8.7.0-v8.8.0-changes.md)

## Version 8.7.0

[Changes for 8.7.0 from 8.6.0](v8.6.0-v8.7.0-changes.md)

## Version 8.6.0

[Changes for 8.6.0 from 8.5.0](v8.5.0-v8.6.0-changes.md)

## Version 8.5.0

- Front End Changes in `cim_setup.js`

### alert_actions.conf

- Content Removed (empty file)

### Other conf file updates

- `commands.conf`, `inputs.conf`, `restmap.conf`
    - Added `python.required` flag for Splunk 10.2+

### Python Changes

- base_modinput.py
    - added `python.required` validation exception
- cim_actions.py
    - Added new CSV Sanitized Reader Method

### Change Data Model

- Removed Constraint `NOT (object_category=file OR object_category=directory OR object_category=registry)`

| Field     | Type     | Required | Change Type | Field Type | Change                  |
|-----------|----------|----------|-------------|------------|-------------------------|
| `results` | `string` | No       | Modified    |            | Removed expected values |

### Endpoint Data Model

| Field                 | Type     | Required | Change Type  | Field Type | Change                            |
|-----------------------|----------|----------|--------------|------------|-----------------------------------|
| `original_file_name`  |          |          | Modification |            | Description change                |
| `parent_process_exec` | `string` | No       | New          | Passed     | Objects: `Filesystem`, `Registry` |
| `parent_process_hash` | `string` | No       | New          | Passed     | Objects: `Filesystem`, `Registry` |
| `parent_process_id`   | `number` | No       | New          | Passed     | Objects: `Filesystem`, `Registry` |
| `parent_process_guid` | `string` | No       | New          | Passed     | Objects: `Filesystem`, `Registry` |
| `parent_process_path` | `string` | No       | New          | Passed     | Objects: `Filesystem`, `Registry` |
| `process_exec`        | `string` | No       | New          | Passed     | Objects: `Filesystem`, `Registry` |
| `process_hash`        | `string` | No       | New          | Passed     | Objects: `Filesystem`, `Registry` |
| `process_path`        | `string` | No       | New          | Passed     | Objects: `Filesystem`, `Registry` |
| `parent_process`      | `string` | No       | New          | Calculated | Objects: `Filesystem`, `Registry` |
| `parent_process_name` | `string` | No       | New          | Calculated | Objects: `Filesystem`, `Registry` |
| `process`             | `string` | No       | New          | Calculated | Objects: `Filesystem`, `Registry` |
| `process_name`        | `string` | No       | New          | Calculated | Objects: `Filesystem`, `Registry` |

### Intrusion Detection Data Model

| Field     | Type     | Required | Change Type | Field Type | Change |
|-----------|----------|----------|-------------|------------|--------|
| `src_ip`  | `string` | No       | New         | Passed     |        |
| `dest_ip` | `string` | No       | New         | Passed     |        | 

### Malware Data Model

| Field     | Type     | Required | Change Type | Field Type | Change                                     |
|-----------|----------|----------|-------------|------------|--------------------------------------------|
| `src_ip`  | `string` | No       | New         | Passed     |                                            |
| `dest_ip` | `string` | No       | New         | Passed     | `Malware_Attacks` and `Malware_Operations` | 

### Network Resolution Data Model

| Field     | Type     | Required | Change Type | Field Type | Change |
|-----------|----------|----------|-------------|------------|--------|
| `src_ip`  | `string` | No       | New         | Passed     |        |
| `dest_ip` | `string` | No       | New         | Passed     |        | 

### Web Data Model

| Field     | Type     | Required | Change Type | Field Type | Change |
|-----------|----------|----------|-------------|------------|--------|
| `src_ip`  | `string` | No       | New         | Passed     |        |
| `dest_ip` | `string` | No       | New         | Passed     |        | 

## Version 6.4.0

- Front End Changes in `cim_setup.js`

### Data Access Data Model

| Field        | Type       | Required | Change Type | Field Type | Change |
|--------------|------------|----------|-------------|------------|--------|
| `dest_bunit` | `<string>` | No       | New         | Lookup     |        |
| `dvc_bunit`  | `<string>` | No       | New         | Lookup     |        |
| `src_bunit`  | `<string>` | No       | New         | Lookup     |        |
| `user_bunit` | `<string>` | No       | New         | Lookup     |        |

### Endpoint Data Model

| Field         | Type       | Required | Change Type  | Field Type | Change               |
|---------------|------------|----------|--------------|------------|----------------------|
| `parent_user` | `<string>` | No       | New          | Calculated |                      |
| `user`        |            |          | Modification |            | Description Modified |

### Network Sessions Data Model

| Field | Type       | Required | Change Type | Field Type | Change |
|-------|------------|----------|-------------|------------|--------|
| `dvc` | `<string>` | No       | New         | Calculated |        |

### Network Traffic Data Model

| Field          | Type       | Required | Change Type | Field Type | Change |
|----------------|------------|----------|-------------|------------|--------|
| `process_guid` | `<string>` | No       | New         | Passed     |        |

## Version 6.3.0

- Front End Changes in `cim_setup.js`

### Authentication Data Model

- Added `result` field, with null default.
- Updated `Failed_Authentication` model with additional OR for `result`
- Updated `Successful_Authentication` model with additional OR for `result`

### Change Data Model

- Added expected values for `object_category`

### Endpoint Data Model

- Added expected values for `process_integrity_level`

## Version 6.2.0

- Front End Changes in `cim_setup.js`

### Data Access Data Model

- Added field `dest_type`
- Moved `signature` from `required -> recommended`

### Endpoint Data Model

- Simplified eval for fields `parent_process_name`, `process_name`
- Added expected value `installed` for field `status`

### Intrusion Detection Data Model

- Added field `dest_type`

### Updates Data Model

- Changed `file_name` to multivalue

## v6.1.0

Base Install.
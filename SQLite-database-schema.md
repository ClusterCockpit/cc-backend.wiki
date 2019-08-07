## Introduction

A SQLite 3 database schema is provided to standardize the job meta data information in a portable way. The schema also includes optional columns for job performance statistics (called a job performance footprint).
The database acts as a front end to filter and select subsets of job IDs, that are the keys to get the full job performance data in the job performance tree hierarchy.

## Database schema

The schema includes 3 tables: the job table, a tag table and a jobtag table representing the MANY-TO-MANY relation between jobs and tags.

Job table schema:
``` sql
CREATE TABLE job ( id INTEGER PRIMARY KEY,
 job_id TEXT, user_id TEXT, project_id TEXT, cluster_id TEXT,
 start_time INTEGER, stop_time INTEGER, duration INTEGER,
 walltime INTEGER, job_state TEXT,
 num_nodes INTEGER, node_list TEXT, has_profile INTEGER,
 mem_used_max REAL, flops_any_avg REAL, mem_bw_avg REAL,
 ib_bw_avg REAL, file_bw_avg REAL);
```
The job meta data includes the `job_id` as used in the job scheduler, the `user_id`, a `project_id` (can also be the group if there are no projects), and a `cluster_id`. Next is the date and time information, all datetime info is in UNIX EPOCH TIME format in seconds: `start_time`, `stop_time`, and `duration`. Duration is redundant but was added for simpler queries. Job batch scheduler meta information is `walltime`, the requested walltime, and `job_state`, what is the final state of the job. The final `job_state` may be batch scheduler specific, but common terms are `completed` for a job finishing without error,`failed` for a job finishing with error code , `cancelled` for a job cancelled by the user, `timeout` for a job running into its walltime limit.


``` sql
CREATE TABLE tag ( id INTEGER PRIMARY KEY, tag_type TEXT, tag_name TEXT);
CREATE TABLE jobtag ( job_id INTEGER, tag_id INTEGER, PRIMARY KEY (job_id, tag_id),
 FOREIGN KEY (job_id) REFERENCES job (id)  ON DELETE CASCADE ON UPDATE NO ACTION,
 FOREIGN KEY (tag_id) REFERENCES tag (id)  ON DELETE CASCADE ON UPDATE NO ACTION );
```
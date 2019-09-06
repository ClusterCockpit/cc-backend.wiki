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
 net_bw_avg REAL, file_bw_avg REAL);
```

The job meta data includes:
* `job_id` as used in the job scheduler
* `user_id`
* `project_id` (can also be the group if there are no projects)
* `cluster_id`

Next is the date and time information, all datetime info is in UNIX EPOCH TIME timestamp in seconds:
* `start_time`
* `stop_time`
* `duration`, this is redundant but was added for simpler queries

Job batch scheduler meta information is:
* `walltime`, the requested walltime
* `job_state`, what is the final state of the job

The final `job_state` may be batch scheduler specific, but common terms are:
* `completed` for a job finishing without error
* `failed` for a job finishing with error code
* `cancelled` for a job cancelled by the user
* `timeout` for a job running into its walltime limit.

Node information consists of:
* `num_nodes`
* `node_list`, comma separated list with node ids. Optional subset of node as processor list in square brackets

`num_nodes` is again redundant but was added for simpler queries. Example for `node_list` with node sharing: `e1011[1-3,4],e1209[5-8]`.

Finally the job performance footprint:
* `has_profile`, indicates if job performance data is available
* `mem_used_max`, maximum allocated main memory in `GB`
* `flops_any_avg`, average flop rate in `GF/s`, double precision flops are scaled to single precision (`flops_any = flops_sp + 2 * flops_dp`)
* `mem_bw_avg`, average main memory bandwidth in `GB/s`
* `net_bw_avg`, average interconnect bandwidth in `GB/s`
* `file_bw_avg`, average parallel file system bandwidth in`GB/s`

The performance foot print as well as the job performance data json files are only available if `has_profile=1`.
A job can be tagged with a string and tags have a type.
The table schemas related to tags are:
``` sql
CREATE TABLE tag ( id INTEGER PRIMARY KEY, tag_type TEXT, tag_name TEXT);
CREATE TABLE jobtag ( job_id INTEGER, tag_id INTEGER, PRIMARY KEY (job_id, tag_id),
 FOREIGN KEY (job_id) REFERENCES job (id)  ON DELETE CASCADE ON UPDATE NO ACTION,
 FOREIGN KEY (tag_id) REFERENCES tag (id)  ON DELETE CASCADE ON UPDATE NO ACTION );
```
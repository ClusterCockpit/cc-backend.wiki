The job archive specifies an exchange format for job meta and performance metric data. It consists of two parts:
* a [[sqlite database schema|SQLite database schema]]  for job meta data and performance statistics
* a [[json file format|Json file format]] together with a [[directory hierarchy specification|Directory hierarchy specification]]

By using an open, portable and simple specification based on files it is possible to exchange job performance data for research and analysis purposes as well as use it as a robust way for archiving job performance data to disk.

# Json file format
## Overview

Every cluster must be configured in a `cluster.json` file.

The job data consists of two files:
* `meta.json`: Contains job meta information and job statistics.
* `data.json`: Contains complete job data with time series

The description of the json format specification is available as [[json schema|https://json-schema.org/]] format file. All json schema files are in [this folder](https://github.com/RRZE-HPC/HPCJobDatabase/tree/master/json-schema).

## Specification `cluster.json`

The json schema specification is available [here](https://github.com/ClusterCockpit/cc-specifications/blob/master/datastructures/cluster.schema.json).

## Specification `meta.json`

The json schema specification is available [here](https://github.com/RRZE-HPC/HPCJobDatabase/blob/master/json-schema/job-meta.schema.json).

## Specification `data.json`

The json schema specification is available [here](https://github.com/RRZE-HPC/HPCJobDatabase/blob/master/json-schema/job-data.schema.json). Metric time series data is stored for a fixed time step. The time step is set per metric. If no value is available for a metric time series data timestamp `null` is entered. 
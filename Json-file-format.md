## Overview

The job data consists of two files:
* `meta.json`: Contains job meta information and job statistics.
* `data.json`: Contains complete job data with time series

The description of the json format specification is available as [[json schema|https://json-schema.org/]] format file. All json schema files are in [this folder](https://github.com/RRZE-HPC/HPCJobDatabase/tree/master/json-schema).

## Specification `meta.json`

The json schema specification is available [here](https://github.com/RRZE-HPC/HPCJobDatabase/blob/master/json-schema/job-meta.schema.json).

## Specification `data.json`

The json schema specification is available [here](https://github.com/RRZE-HPC/HPCJobDatabase/blob/master/json-schema/job-data.schema.json). Metric time series data is stored for a fixed time step. The time step is set per metric. If no value is available for a metric time series data timestamp `null` is entered. 
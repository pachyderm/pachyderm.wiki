## Goals

* Assert that Pachyderm works correctly in a big cluster under big workloads.
* Obtain specific performance figures for some common workloads.

## Infrastructure

There are four main infrastructure types that we want to run our tests against:

* EC2 + S3
* GCE + GCS
* On-prem + S3
* On-prem + Ceph (local)

We will start with GCE + GCS because we have a lot of free GC credits.

## Test cases

### Word Count

Word count is probably the most famous map-reduce workload.

## Benchmark results
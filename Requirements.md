# Introduction

## Requirement Gathering

These requirements where gathered from different Invenio based services, i.e.:
- EUDAT B2SHARE
- CERN Document Server
- Zenodo
- Archivematica/SIP Store integration

## Goal

These requirements cover all mentioned statistics related features. The goal is not to implement everything listed here, but rather to keep a record of all this input so that different teams can contribute to this project without loosing any past knowledge.

This document will evolve with time as more input comes in.

Some features will be marked as "out of scope", which means that they will not be implemented in this module. They might however be implemented in another module.

## Rules

Features should be prioritized as best as possible. For each feature the services expecting them should be listed with their deadline. When no deadline is given the priority will be "nice to have".


# Requirements

## Type of data

### Fine grained events

**Admin investigation**

The goal is to help administrators investigate low level events. Ex: a spike of activity. Very little processing would be done on this data.

*Example of data: One page view of a record with information about the user who performed it.*

The current version of CDS server (based on Invenio 1) pushes all events in a "statistics/log" elasticsearch server.

**Audit Log**

Zenodo mentioned a need for an **audit log** enabling the following kind of queries:
- List events that a user has performed.
- List events that are performed on an organisation.

This audit log is **OUT OF SCOPE** of this module. But the data registered by invenio-stats could be used for that too.

**OUT OF SCOPE: presenting/querying fine grained events.** However registering low level events seems to be in scope. The querying could be done by another module or directly via Kibana.

### high level statistics

More aggregated statistics like counters, "Top N" lists, maps...
High level statistics need to be computed from low level events. This processing can be done either at run time or with partial preprocessing.

Examples:

Dashboard   | Statistic | CDS | B2SHARE | Zenodo
----------- | --- | --- | --- | ---
Record      | # page views of the record page () | August? | ASAP | ASAP |
Record      | # download of the record (counting all files download as 1 download) |  | Nice | |
File        | # downloads per file in the record. | August? | ASAP | ASAP |
Collection  | # new records for the entire collection. | August? | | |
Collection  | # new submissions for the entire collection. | August? | | |
Collection  | Particular features usage (e.g. # of comments, # of alerts, usage of recommendations, etc.) | August? | |
Collection  | # record views for the entire collection | | | ASAP |
Collection  | # file download for the entire collection | | | ASAP |
Collection  | Top uploaders in collection | | | ASAP |
Collection  | Open access vs closed access | | | ASAP |
Collection  | World map with where users are coming from | | | ASAP |
User        | # record views for all the users records | | | ASAP |
Circulation | # renewals, loans, overdue... | August? | | |

Note: Collection ~= community

Some services would need a **history of the statistic**. Example: #File downloads per day/month, since one year, possibly since the beginning.

This history would **need to be queried, filtered** so that only a given range is displayed.


## Presentation/Access

### Dashboard/Custom Pages

One page containing multiple statistics from the point of view of a Record, a Community, a User...

**Needed by: CDS, Zenodo, Archivematica integration**

### Dedicated REST API via AJAX queries

AJAX queries to the REST API returning statistics. This would make statistics filtering more dynamic from the UI point of view.

Needed by: Zenodo, B2SHARE and CDS
Priority: Important but not blocking.

### Statistics added to existing endpoints

Statistics could be added when returning resources on existing endpoints.
Example:
```
$ curl -XGET /api/records/123
{
  "metadata": {...},
  "links": {...},
  "stats": {
    "views": 42,
    "downloads": 10
  }
}
```

This would be done as a first approach by custom B2SHARE code, thus not part of this module.

This is **OUT OF SCOPE**

### Kibana/Elasticsearch

Statistics would be accessed via Kibana. This is only for administrators.
Nothing needs to be done as long as the statistics are in elasticsearch.

Needed by: CDS


## Access control


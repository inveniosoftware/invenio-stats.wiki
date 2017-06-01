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

## Type of statistics

### Fine grained statistics

The goal is to help administrators investigate low level events. Ex: a spike of activity. Very little processing would be done on this data.

*Example of data: One page view of a record with information about the user who performed it.*

Zenodo mentioned a need for an **audit log** enabling the following kind of queries:
- List events that a user has performed.
- List events that are performed on an organisation.

The current version of CDS server (based on Invenio 1) pushes all events in a "statistics/log" elasticsearch server.

**OUT OF SCOPE: presenting/querying fine grained events.** However registering low level events seems to be in scope. The querying could be done by another module or directly via Kibana.

### high level statistics

More aggregated statistics like counters, "Top N" lists, maps...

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

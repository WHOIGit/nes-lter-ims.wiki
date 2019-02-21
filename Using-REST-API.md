> Note: The REST API is currently experimental and subject to revision.

## Overview

The REST API provides a set of URLs from which your code can directly access conveniently-formatted NES-LTER datasets. To do this, construct a URL according to the instructions below, and use one of the provided code snippets to fetch the data.

## URL syntax

Several data types are currently provided:
* CTD casts and metadata related to them
* Underway data

URLs begin with a standard URL prefix followed by a data type indicator followed by the cruise ID followed by parameters. For example, to fetch CTD cast 8 from en608, use the following URL:

[https://nes-lter-data.whoi.edu/api/ctd/en608/cast_8.csv](https://nes-lter-data.whoi.edu/api/ctd/en608/cast_8.csv)
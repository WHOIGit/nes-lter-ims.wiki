> Note: The REST API is currently experimental and subject to revision. The data provided may have quality issues and may require revision; it is provided as-is.

## Overview

The REST API provides a set of URLs from which your code can directly access conveniently-formatted NES-LTER datasets. To do this, construct a URL according to the instructions below, and use one of the provided code snippets to fetch the data.

Several data types are currently provided:
* CTD casts and metadata related to them
* Underway data

## URL syntax

URLs begin with a standard URL prefix followed by a data type indicator followed by the cruise ID followed by parameters. For example, to fetch CTD cast 8 from en608, use the following URL:

[https://nes-lter-data.whoi.edu/api/ctd/en608/cast_8.csv](https://nes-lter-data.whoi.edu/api/ctd/en608/cast_8.csv)

Example URLs for all data types are given below.

### CTD URLs

* CTD metadata provides a list of casts for a given cruise along with metadata about each cast (e.g., time, lat/lon, nearest station). For example

> [https://nes-lter-data.whoi.edu/api/ctd/en617/metadata.csv](https://nes-lter-data.whoi.edu/api/ctd/en617/metadata.csv)

* CTD bottle data provides a list of niskins along with data from the CTD as it has been provided by the SeaBird CTD processing software. For example

> [https://nes-lter-data.whoi.edu/api/ctd/en608/bottles.csv](https://nes-lter-data.whoi.edu/api/ctd/en608/bottles.csv)

* CTD bottle summary data provides a concise summary of when and where each bottle was fired. For example:

> [https://nes-lter-data.whoi.edu/api/ctd/en627/bottle_summary.csv](https://nes-lter-data.whoi.edu/api/ctd/en627/bottle_summary.csv)
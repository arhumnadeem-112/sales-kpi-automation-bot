# Sales KPI Automation Bot

An end-to-end RPA pipeline built in UiPath Studio Web that ingests daily
sales data from multiple regional sources, consolidates it into a single
master spreadsheet, and refreshes a live KPI dashboard, eliminating manual
data consolidation work entirely.

## The problem

A fictional retailer receives daily sales exports from three regional
stores (North, South, West) as separate CSV files. Consolidating these by
hand into a single reporting view, checking formats, merging records, and
updating a dashboard, is repetitive, error-prone, and takes real analyst
time every single day. This bot automates that entire pipeline.

## How it works

The bot runs as a scheduled UiPath process that:

1. Pulls the daily regional sales CSVs from a connected Google Drive 
folder
2. Validates and merges the three regional files into a single 
consolidated
   dataset
3. Loads the consolidated data into a master Google Sheet
4. Refreshes a live KPI dashboard (revenue trends, day-over-day growth,
   regional performance, top products, sales rep leaderboards) with zero
   manual intervention
5. Sends a notification via Gmail once the run completes

**Live dashboard output**: [Google Sheets KPI 
Dashboard](https://docs.google.com/spreadsheets/d/1bX6UffZsqST9bWxfcofopfv8VaGGrB1PhZYwyWM2mV4/edit?gid=0#gid=0)

## Business impact

Based on the estimated manual consolidation time this replaces, the bot
eliminates approximately 6 hours per week of manual data entry and cross-
referencing, roughly 300 analyst hours saved annually, translating to
about $15K in labor reallocation, while reducing manual data entry error
rates from an industry-standard 1-4% down to effectively zero through
deterministic, rule-based transformation logic and full audit
traceability.

## Tech stack

UiPath Studio Web, Google Sheets integration, Google Drive integration,
Gmail integration (all via UiPath's native connectors).

## What's in this repo

| Path | What it is |
|---|---|
| `RPA Workflow/Main.xaml` | The core automation workflow |
| `RPA Workflow/project.json` | Project configuration and dependencies |
| `RPA Workflow/entry-points.json` | Process entry point definition |
| `resources/solution_folder/connection/` | Connection definitions for 
Gmail, Google Sheets, and Google Drive (metadata only, no credentials) |
| `resources/solution_folder/process/` and `package/` | Process and 
package resource definitions |
| `data/` | Sample daily regional sales files (North, South, West) used as 
bot input |

## Note on data

The sales data in `data/` is synthetic, generated for coursework purposes,
and does not represent a real retailer or real transactions.

## Limitations

This is a proof-of-concept automation built for a course project, running
as a single-desktop-style Studio Web process rather than a hardened
enterprise deployment. It doesn't yet handle malformed input files,
schema drift across regional exports, or automated retry/failure
notification beyond a basic completion email.

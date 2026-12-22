# lohob

Clock page CLK2612221255B, published 2026-12-22 12:55 UTC.

lohob takes a tide-prediction table exported from a harbour office or a public data source and cleans it into a consistent CSV that other tools can read. Raw exports often come with stray header lines, mixed date formats, times written in local and UTC side by side, heights in both feet and metres, and blank rows at the bottom. lohob repairs those problems, drops duplicates, and reports anything it cannot fix instead of guessing.

Installing

lohob ships as a single script that relies only on the standard library. Drop it somewhere your shell can find it and mark it runnable. It needs Python 3.8 or later. It reads from a file or from standard input, so it can sit at the start of a pipeline.

What it produces

The output has five columns in fixed order: date, time_utc, event, height_m and station. Dates are ISO 8601. Each row is one high or low water event. Heights are converted to metres with two decimal places, and the station name is taken from the export header.

Examples

Clean a raw export and save the result:

    $ lohob raw_export_2026.csv > tides_clean.csv
    read 1460 rows, wrote 1452, dropped 8
    dropped: 2 duplicate, 4 blank, 2 unparseable

Read from standard input:

    $ cat raw_export_2026.csv | lohob - > tides_clean.csv

Convert all heights to feet:

    $ lohob --units ft raw_export_2026.csv > tides_ft.csv

Show only one year, and only low water events:

    $ lohob --year 2026 --event low raw_export_2026.csv

Write the problem rows to a separate file without stopping:

    $ lohob --report problems.txt raw_export_2026.csv
    wrote 8 problem notes to problems.txt

Options

    --units m|ft       height unit for output, default m
    --zone OFFSET      treat input times as this UTC offset, e.g. +10:00
    --year YYYY        keep only events from this year
    --event high|low   keep only one kind of event
    --report FILE      write dropped and repaired rows to a file
    --keep-duplicates  skip duplicate removal

Exit codes

0 means the output was written cleanly. 1 means the output was written but some rows were dropped. 2 means the input could not be parsed at all.

Known limits

lohob does not compute tides. It only cleans the figures it is given, so the quality of the output depends on the source. It assumes the file covers a single station; a file that mixes two harbours will be merged, so split it first. Daylight saving changes are handled only when --zone is given explicitly, because the export header does not always say which rule was used.

Quick answers

Is it safe for navigation? No. Use the published tables from the official source for passage planning. lohob is only a tidy-up step for a spreadsheet or a chart.

Why are two rows dropped as duplicates when the times look different? They share the same date, event type and station, and the height difference is under a centimetre. Use --keep-duplicates to keep both.

Does it fill in missing values? No. A row with a missing height is reported and dropped rather than estimated.

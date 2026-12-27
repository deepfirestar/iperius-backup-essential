<h1 align="center">Iperius Backup Essential - Scheduled File and Drive Backup Software for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a7ea4?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>Iperius Backup Essential, Windows backup software, scheduled file backup, drive imaging, local and remote destinations</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Iperius Backup Essential on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Setup Assistant</h2>

<p align="center">
  <a href="https://deepfirestar.github.io/iperius-backup-essential/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## The user

A systems administrator at a small dental practice, running a mixed Windows 10 and 11 fleet for teams of about twelve workstations and two servers. Has used Iperius Backup Essential for four years to keep patient records, billing exports, and shared drives copied to a NAS and an offsite drive every night.

## Opening question

> Q: What does a normal week of backups look like for you?

The job list in Iperius Backup Essential does most of the work. Two file backups run nightly to the NAS, one full drive image runs every Sunday, and a small SQL dump goes out each morning before the staff arrive. I open the log view once per day, confirm green rows, and move on.

## On the workflow

> Q: How do you set up a new backup job from scratch?

I start from the New Backup Job wizard and pick the backup type first, usually File Backup for shared folders. Then I add the source paths, tick the subfolders and exclusion filters, and set the destination. The schedule tab is where I set the daily time and the weekly full run. The wizard is straightforward.

> Q: What does a mid-session adjustment usually involve?

Mostly it is the Exclusion Filters. Someone needs a folder skipped or a temp file pattern ignored, and I edit the job item directly in the tree rather than recreating it. For a bigger change, like a new destination path, I clone the existing job, adjust the destination, and the schedule carries over.

> Q: How do you confirm everything finished correctly?

I check the job summary panel after the scheduled window and read the last run status. For anything suspicious, I open the destination folder and spot check a file's modified date. The email notifications are also on, so I get a message if a job failed or ended with errors. I do not do a full restore test weekly.

## Hot takes

| Topic | Hot take |
|---|---|
| Zip compression | best kept at defaults |
| Drive imaging | worth learning early |
| Full backup frequency | weekly is fine |
| Email notifications | turn them on immediately |
| Exclusion filters | underrated |

## Closing question

> Q: What would you tell someone starting with Iperius Backup Essential today?

Set the email notifications before the first scheduled run, not after you miss a failure. A job that silently writes nothing is worse than no job at all. Once the error alerts are working, the rest of the scheduling and filters are easy to build on.

## Notes

Iperius Backup Essential is a product of Enter Software. Screens and terminology can shift between releases, so confirm specifics against the vendor documentation for the version you are running.

<!-- m:474351351d -->


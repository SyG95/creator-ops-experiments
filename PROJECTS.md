# Projects

Korean: [PROJECTS.ko.md](./PROJECTS.ko.md)

This page describes the experiments at a high level. It intentionally separates technical progress from real public adoption.

## Status Labels

- `Prototype deployment tested, not officially shared`: a prototype may have been deployed or tested, but it has not been officially introduced to the streamer's audience.
- `Internal validation`: used to check operational ideas or data correctness, not a public service.
- `Internal use`: used privately by the developer/operator as a viewing or checking tool.
- `Early prototype`: still far from production use.
- `Paused / archived`: technically explored, but not an active product direction.
- `Technical validation only`: technically tested, but not a public-facing or active product.
- `Archived prototype`: kept as historical reference, not an active direction.

## Schedule / Status Board

Status: `Prototype deployment tested, not officially shared`

A web-based schedule and status board for streamer operations.

It began as a schedule calendar, then expanded into a structure for status, notices, long-running content progress, monthly poster placement, and weekly summaries. The goal is to make operational information easier to understand without turning the page into a fan community or a generic calendar app.

Current reality:

- A prototype deployment has been tested.
- It has not been officially shared with the audience.
- It should be described as an experiment in streamer operations communication, not as a fully adopted service.

## Reward Tracking

Status: `Internal validation, not officially shared`

A reward-tracking and validation direction for streamer reward operations.

The idea is to help operators avoid missing promised rewards by preserving records and checking whether internal records match expected reward rules. The current direction keeps the existing internal workflow as the operational source of truth while testing a database-backed validation and monitoring layer.

Current reality:

- It does not expose all donation records.
- It focuses only on selected reward-related events needed for validation.
- It has not been officially shared with the audience.
- The part currently checked most often is internal monitoring and validation by the developer.

## Reward Event Monitoring / Validation

Status: `Internal use`

An internal monitoring layer for checking whether reward-related event collection and validation are behaving as expected.

This is currently closer to an operator/dev verification tool than a public fan-facing product. Its current value for the developer/operator is in detecting issues, validating assumptions, and making internal operational checks easier to inspect.

Current reality:

- Used internally by the developer.
- Not intended as a public service in its current form.
- Public descriptions should stay abstract and avoid operational details.

## Poster Maker

Status: `Early prototype`

A lightweight poster-making tool for streamer announcements, outfit lists, roulette/reward notices, and monthly content posts.

The direction is not to generate AI artwork or replace professional design tools. It is to help organize human-made source images with better spacing, layout, typography, background handling, and PNG export.

Current reality:

- Started recently.
- Still in an early, unfinished state.
- Potentially easier to discuss publicly because it can be separated from sensitive operational data.
- Still needs feedback from people who understand streamer announcement workflows and visual refinement.

## VOD / YouTube Upload Workflow

Status: `Technically validated, currently paused / mostly archived`

A VOD workflow direction that explored preparing upload metadata, tracking upload state, and connecting Google Drive to private YouTube uploads.

The technical experiments validated a limited Drive-to-YouTube upload flow under controlled conditions. However, the practical need changed, so this direction is not currently active.

Current reality:

- Technical validation happened.
- It is not currently used in practice.
- It should be described as a paused technical exploration, not as an active product.

## OAuth Upload Server

Status: `Technical validation only, not public-facing`

A separated OAuth and upload authority service explored for secure upload workflows.

The idea was to keep token and upload authority outside of the desktop app and expose a job/progress upload flow. For public documentation, this should remain a high-level architecture note only.

Current reality:

- Useful as a technical learning and validation artifact.
- Not public-facing.
- Not suitable for detailed public documentation because of security-sensitive context.

## Archived CLI Upload Prototype

Status: `Archived prototype`

An early command-line prototype used to test whether private YouTube uploads from Drive files were technically possible.

Current reality:

- Superseded by later experiments.
- Kept as historical reference.
- Not an active product direction.

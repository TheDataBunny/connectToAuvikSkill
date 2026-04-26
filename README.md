<p align="center">
  <img src="connectToAuvikIcon.png" alt="Connect to Auvik skill icon" width="240">
</p>

# Connect to Auvik Skill

This repository contains a starter skill template for connecting to the Auvik API. It is intended to help an administrator get up and running quickly with a consistent base prompt and workflow for device lookups, MAC address retrieval, tenant access, and CSV enrichment.

## Template Notice

This skill is a template to get started. Before using it in a real environment, the administrator must replace the placeholder values with the actual Auvik environment details for their tenant.

Any replacement fields are enclosed in `< >`. These placeholders are not valid production values and must be updated before use.

Examples include:

- `<organization name>`
- `<yourloginemail@email.com>`
- `<your-auvik-api-key>`
- `<your-auvik-tenant-id>`
- `<5>`

## Included Files

- `connectToAuvikSkill.md` contains the skill prompt and Auvik API workflow guidance.
- `connectToAuvikIcon.png` is the icon displayed at the top of this README.

## What The Skill Covers

- Auvik API base URL structure
- Basic authentication requirements
- Tenant-scoped API requests
- Device lookup by IP address
- MAC address retrieval from device detail records
- Tenant listing
- CSV processing workflow for updating device and MAC address data

## Setup

1. Open `connectToAuvikSkill.md`.
2. Replace every placeholder wrapped in `< >` with the administrator's actual Auvik environment values.
3. Review the API rules and gotchas before running requests.
4. Save the updated skill content for use in the target environment.

## Important Notes

- The skill expects tenant-aware API requests and includes reminders to pass the tenant parameter.
- The device info endpoint does not return MAC addresses directly; the detail endpoint is required.
- If a queried IP address returns no device, the device may not yet be inventoried in Auvik.

# NetSuite Security for Splunk

**Download:** [netsuite_security_for_splunk-1.0.0.tgz](https://github.com/zmour/netsuite_security_for_splunk/releases/latest)

![Overview, with demo data](.github/overview.png)

Security of NetSuite: logons, changes to bank details, users and rights, deletions. Simple charts, 5 alerts.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: NetSuite ERP Audit Add-on for Splunk

## Install

Install the app on your search heads. No setup.

## What it writes

Nothing: the app only reads. The alerts are disabled.

## Limits

- The app shows what the audit of NetSuite records: turn it on for the records that matter
- The subject of a change comes from the names of the record and of the field: check it with your data
- Oracle NetSuite is a trademark of its owner, which has no link with this app

## Indexes

The searches look in these indexes. Change the macro in Settings, Advanced search, Search macros, if your data is elsewhere.

- erp_index: index IN (main, erp)

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Changes](.github/screenshots/2_changes.png)

![Logons](.github/screenshots/3_logons.png)

![Sources](.github/screenshots/4_sources.png)

![Guide](.github/screenshots/5_guide.png)

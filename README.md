# One Git commit exceeds 2 GiB

The trigger adds six distinct 350 MiB Git blobs in one commit (2,202,009,600 raw bytes). No individual file exceeds 400 MiB. The data compresses well, so raw commit size and push pack size can be measured separately.

This repository contains synthetic data only. It is a source fixture, not a record of a migration result.

[Documented migration limits](https://docs.github.com/en/migrations/using-github-enterprise-importer/ado/understand-migrations-from-azure-devops-to-github#limitations-on-migrated-data)

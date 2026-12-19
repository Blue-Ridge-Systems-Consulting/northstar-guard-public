# Limit macOS and Fedora validation jobs · December 18, 2026

Bound the macOS build to 15 minutes and Fedora validation to ten. Keep source access read-only and discard checkout credentials. No release changes.

Actionlint and diff checks passed. Revert through a reviewed change if validation regresses.

# Test Metadata Repository: Duplicate Labels

This repository contains duplicate label definitions with different configurations.
Used for testing duplicate handling in RepoRoller integration tests.

## Structure

- `global/defaults.toml` - Valid global configuration
- `global/standard-labels.toml` - Contains duplicate "bug" label with different colors

## Purpose

Tests how RepoRoller handles duplicate label definitions:
- Does it use the first definition?
- Does it use the last definition?
- Does it report an error?

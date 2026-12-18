# PROCESS

## Architecture
- GitHub repository: data-quest
- Development environment: Databricks
- Storage: Unity Catalog managed volume
- Raw data location: /Volumes/workspace/bls_quest/raw/
- Planned data sources: BLS PR files and population API JSON
- Manifest-based incremental ingestion, dynamic file listing, User-Agent for BLS policy.

## Trade-offs
- Selected managed volumes for simpler storage management.
- Using GitHub integration for version control.
- Further design decisions will be documented during implementation.

## AI usage
- Used Claude for guidance.
- Used AI assistance to understand BLS file documentation and access policies.
- Verified configuration through Databricks UI.
- Will document AI-generated code, manual corrections, and testing results.

## Retrospective
- Completed initial GitHub and Databricks setup.
- Established the storage structure and repository layout.
- Reviewed BLS documentation.
- Challenges, fixes, and lessons learned will be added as development progresses.

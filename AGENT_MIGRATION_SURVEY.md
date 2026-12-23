# Home MD protocols and WESTPA examples

Surveyed 2026-12-22 EST · `~/VersionControlled` · Git HEAD `f8a8f8b` plus local files

This is a migration record. It adds no startup requirements. Findings come from source, configuration and document inspection. No scientific tests or jobs ran.

## Scientific purpose

Support RNA hairpin MD protocols for 1hs3 and 2KOC, including conventional analysis and weighted-ensemble examples.

## Architecture

md_protocol/ holds setup and analysis, simulations/ contains system-specific work, and westpa/ holds examples and tools.

## Current development

The latest commit updates figure conventions and points binning guidance to system.py. The cpptraj pipeline has its own USER_GUIDE.md and full_pipeline.py.

## Dependencies

README.md names AMBER 24, the rna conda environment, WESTPA, cpptraj and Barnaba. Confirm installed versions separately.

## Entry points

For analysis start at md_protocol/03_analysis/claude_cpptraj_pipeline/full_pipeline.py. For the 2D example inspect westpa/Example2D_RMSDMinDist/system.py and west.cfg.

## Testing

Check masks, units, time conversion and frame alignment. The 2D guide places RMSD before minimum distance, opposite Trial 5. Verify against the producer before reuse.

## Research workflow

Protocol and example maintenance, with simulation approvals and separate analysis work. No staged program was established by this survey.

## Data

Preserve topology, folded references, initial conditions and run files. Distinguish analysis products from source trajectories.

## Permissions

Safe source inspection is possible. Obtain explicit approval for initialization, HDF5 access and submission.

## Existing instructions

Keep coordinate order, reference selection and restart hazards. Remove repeated command tutorials and environment assumptions that can be verified at use time.

## Directory boundaries

Keep a root pair and a short pair at westpa/Example2D_RMSDMinDist/. The cpptraj user guide already covers routine usage.

## Changeover record

2026-12-22 — Survey completed. Existing instructions remain active. No files superseded or archived. At cutover, record each original path, dated archive path, replacement or retirement, verification result and any unresolved differences here.

### 2026-12-22 — shared instructions installed

Verified file contents and local imports on disk. No scientific runs or live client tests. Archived names are relative to the group archive/agent-instructions/ directory. Checksums are SHA-256.

- `/users/ithomps3/VersionControlled/AGENTS.md` — new
- `/users/ithomps3/VersionControlled/CLAUDE.md` — replaced, archived as `2026-12-22__home__VersionControlled__CLAUDE.md` (2066893504f5e36bbefa42b30929305d844402955d28aa8138c4c5c53138f3b7)
- `/users/ithomps3/VersionControlled/westpa/Example2D_RMSDMinDist/AGENTS.md` — new
- `/users/ithomps3/VersionControlled/westpa/Example2D_RMSDMinDist/CLAUDE.md` — replaced, archived as `2026-12-22__home__VersionControlled__westpa__Example2D_RMSDMinDist__CLAUDE.md` (e6c81c8f51d2fbd37698710ed962cf1eef1f9d0d3a22c2802b47adfa67ac2bfa)

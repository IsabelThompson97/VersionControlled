# RNA hairpin simulation protocols

This repository holds AMBER protocols and example WESTPA systems for
hairpin dynamics. Confirm system, force field, topology, masks, time units
and reference before transferring an analysis between 1hs3 and 2KOC.

For setup and production follow md_protocol/ in physical order. For analysis
start at md_protocol/03_analysis/claude_cpptraj_pipeline/full_pipeline.py.
Use pipeline_template.py for one observable and scripts/cpptrajAnalysis.py
for parsing and frame conversions. Separate reusable templates from outputs
in the adjacent cpptraj/ tree. Check AMBER, cpptraj, Barnaba and the rna
environment against the actual runner before reproducing results.

Under westpa/ distinguish the 1D RMSD example from the 2D system. Verify
the coordinate producer, system.py and west.cfg together. Never traverse
seg_logs/ or traj_segs/. Never open west.h5 or backups without approval.
Do not initialize, restart, run or submit without explicit permission.
Show bin changes before editing. No compute on the CRC login node.

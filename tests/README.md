# Test and acceptance records

No application tests were executed during repository setup.

Use TEST_RECORD_TEMPLATE.md for each meaningful acceptance run. Keep these environments separate:

- Host file/source inspection.
- Accelerated XRoar.
- Normal-speed XRoar with the relevant CoCo configuration.
- Physical 64K CoCo 2 with CoCoSDC.

Record the exact commit, program and disk versions, settings, steps, observed outcome, and reporter. A pass in one environment does not establish a pass in another.

For integrated applications, include repeated CoCoDesk → application → CoCoDesk cycles and verify saved data after relaunch.

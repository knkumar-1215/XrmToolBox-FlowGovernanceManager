\# Changelog



All notable changes to this project will be documented here.



\## \[1.0.6] - 2026-12-15



\### Fixed

\- Package now includes MiniExcel.dll, so Export to Excel works when the tool is installed from the Tool Library



\## \[1.0.5] - 2026-12-05



\### Added

\- Score Breakdown panel — click any flow row to see which deductions applied and why



\### Fixed

\- Flow run data now correctly scoped per flow

\- Score breakdown no longer auto-shows on initial load

\- Breakdown panel clears when filters or Load Flows resets the grid



\### Changed

\- Removed two scoring deductions that could never trigger with the 30-run query window



\## \[1.0.0] - 2026-11-14



\### Added

\- Health score calculation for every Power Automate flow (0-100 scale)

\- Color-coded dashboard with Healthy, At Risk, and Critical bands

\- Scoring deductions for inactive owner, never-run flows, high error rate, flow turned off, and inactivity

\- Filter by health status and flow status

\- Export full flow report to Excel

\- Last Successful Run column to distinguish flows that never ran from flows that ran but failed

\- xUnit test suite covering all scoring scenarios


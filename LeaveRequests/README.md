# Leave Requests (UiPath REFramework)

Decides each leave request in `Data/LeaveRequests.xlsx` (sheet Requests), saves every result
before moving on, and emails HR one summary at the end.

## Rules
- Days missing or 0: **Needs fixing** (business exception, not retried)
- Days greater than Balance: **Rejected: not enough balance**
- Otherwise: **Approved**, NewBalance = Balance - Days
- Unplanned error: retried once, then **Failed**; two failed requests in a row stop the run

## Workflows
| Workflow | Job |
|---|---|
| Framework/GetTransactionData.xaml | Reads the sheet once, returns one row per transaction |
| Framework/DecideLeaveRequest.xaml | Decides one request |
| Framework/Process.xaml | Invokes the decision and keeps the result |
| Framework/WriteResult.xaml | Writes the result to `Data/Output/LeaveResults.xlsx` |
| Framework/SendSummaryEmail.xaml | Sends one email with the counts and the workbook |

## Setup
1. Settings are in `Data/Config.json`.
2. Create an Orchestrator credential asset `LeaveMailCredential` (sender address and app password).
3. Run `Main.xaml`.

Run evidence is in [Evidence](Evidence/README.md).

# Run evidence

| File | What it shows |
|---|---|
| OutputPanel_HagarGamal.png | End of the final full run: no more data, summary email sent |
| SummaryEmail_HagarGamal.png | Email of the final full run with LeaveResults.xlsx attached |
| StoppedRun_HagarGamal.png | Labelled crops from four screenshots of the forced stopped run |
| 1_FullRun/ | Final full run: 7 Approved, 3 Rejected, 2 Needs fixing |
| 2_ForcedStoppedRun/ | Forced failure test, original screenshots and its email |

## The stopped run was forced on purpose
The Balance of L-05 and L-06 was set to `abc` to cause two unplanned errors in a row.
The red errors in that folder are the expected result of this test: each request was tried
twice, marked Failed, and the run stopped after 6 requests as failed.
The input file was then restored (L-05 = 12, L-06 = 2) and the full run repeated.

# Testing and results

The prototype was tested end to end by the team. Full photos, sheet screenshots and the SMS capture are in Chapter 5 of the [final report](reports/EVM-2.0-Final-Report.pdf).

## Scenarios

| # | Scenario | Expected | Result |
|---|---|---|---|
| 1 | Enrolled voter, fingerprint and face both match | OLED greets voter, vote is accepted, row appears in the log sheet, vote count updates, SMS received | Passed |
| 2 | Second enrolled voter, same flow | Same as above, logged under the second voter | Passed |
| 3 | Fingerprint matches, face does not | Vote rejected, OLED shows *Face Doesn't match* | Passed |
| 4 | Finger not enrolled in the sensor | No match, no voting prompt | Passed |

## Evidence

| | |
|---|---|
| ![Voter 1 verified](images/hardware/verification-user1.jpg) | ![Voter 2 verified](images/hardware/verification-user2.jpg) |
| Enrolled voter 1 identified | Enrolled voter 2 identified |
| ![Not enrolled](images/hardware/verification-not-enrolled.jpg) | ![Serial output](images/software/04-match-id1-serial.png) |
| Unenrolled finger rejected | Serial monitor output for a match |

## What was not measured

No false-accept / false-reject rates, latency figures or load tests were collected; results are functional demonstrations with a handful of users.

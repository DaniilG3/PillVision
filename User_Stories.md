# Assignment 4 — User Stories and Use Cases

| Category | Stakeholder |
| --- | --- |
| Primary | Pharmacy technician |
| Secondary | Pharmacy manager |
| Hidden | Pharmacist-in-charge for controlled substances |

## User stories

**US-01 (Primary)** As a pharmacy technician who fills about 100-200 pills a day, I want to be able to count tablets without manually counting them by hand, so that I can fill each prescription faster and to stop double counting the trays.

**US-02 (Secondary)** As a pharmacy manager, I want to know how many pill counts needed correction and how long each counting took, so that I can show whether PillVision saves us money based on the staff hours.

**US-03 (Hidden)** As the pharmacist responsible for Schedule records, I want to be able to get the old records of who and when counted pills so that I can show the board or inspectors proof non violating rules.

## Use cases

### UC-01: Count tablets for a prescription

- **Expands:** US-01
- **Primary actor:** Pharmacy technician
- **Secondary actors:** Pharmacy management system (PMS); pharmacist

#### Preconditions

1. The technician is logged in to the PillVision station, and the screen shows their data like name.
2. The station’s working calibration test is passed with green checkmark.
3. The prescription exists in the PMS with a drug and prescribed quantity, and the label barcode scans.
4. The counting tray is empty.

#### Main success flow

1. Technician scans the prescription label barcode.
2. The system retrieves the drug and quantity from the PMS and shows them.
3. Technician pours tablets onto the tray and spreads them out.
4. System captures the tray image, marks each detected tablet and displays the count.
5. Technician removes or adds tablets until the count reaches the quantity.
6. Software shows "Count matches" when the count equals the quantity.
7. Technician confirms the count.
8. Software saves the count record (prescription number, count, image, technician ID, timestamp) and sends it back to the PMS.

#### Alternate flow A1: tablets touching (branches at step 4)

1. Software shows a region where detection confidence is below 0.80 and shows "spread tablets in the outlined area".
2. Technician spreads the tablets in that specific region.
3. Software recaptures the image and returns to step 4.

#### Exception flow E1: count cannot be confirmed (branches at A1 step 3)

1. A low-confidence region remains after the third capture.
2. Software shows "Manual count required".
3. Technician counts by hand, and then enters the count and selects a reason.
4. System saves the record as a manual count and flags it for pharmacist double-check.

#### Postcondition

A count record equal to the prescribed quantity, with its image, technician ID and timestamp, exists in PillVision and the PMS at the same time.

#### Acceptance criteria

**AC-01.1 (main flow)** Given a prescription for 30 tablets is scanned and 30 non-touching tablets lie on the tray, When the station captures the tray image, then the displayed count is 30 and within the 2 seconds, the status will read "count matches".

**AC-01.2 (exception flow E1)** Given a low-confidence region has remained through 3 captures for the same prescription, then a manual entry needs to be made and given a reason why it had to be entered manually, then it saves so that the pharmacist knows and records.

# Rapid POS e4473 Release Notes
Release Date: November 30, 2026

---

## Overview
This release includes an enhancement to the Rapid Form Assistant and bug fixes for the e4473 Cashier App and the Rapid Form Assistant, improving NICS section validation and ensuring NICS responses are only entered on the correct e4473 when the user chooses to enter them.

Note: If your store does not use the Rapid Form Assistant, you can disregard the Form Assistant portions of this release.

The Rapid Form Assistant update has been submitted to the Web Store for approval, which typically takes a few hours but can take up to 72 hours. Once approved, the Form Assistant should update automatically. You can also manually check for and apply the update from your browser's extensions page.

---
 
## New Features & Enhancements
 
### Rapid Form Assistant
 
#### Prevent NICS Entry When Saved Response Does Not Match Open e4473
Added a check to prevent the NICS response from being entered when the response saved in the Form Assistant does not match the e4473 currently open.
- The Form Assistant saves the most recent NICS response captured along with the customer name.
- Previously, if the name on the saved response did not match the open e4473, nothing prevented that response from being entered on the wrong customer's form.
- The NICS date, NTN, and transaction status can now only be entered when the saved response matches the open e4473.
  
---
 
## Bug Fixes

### e4473 Cashier App

#### 27d Proceed Date Validation Fix
Fixed an issue where entering a Proceed date in field 27d returned a validation error referencing the 27a date.
- Previously, the validation was checking the 27a date instead of the 27d date, which caused an incorrect error when a valid 27d Proceed date was entered.
- Validation now correctly evaluates the 27d date.

### Rapid Form Assistant

#### NICS Response Auto-Population Fix
Fixed a rare, intermittent issue where the NICS response saved in the Form Assistant could populate on Section C of the e4473 without the user choosing to enter it.
- Under a rare combination of conditions while Section C was open, the NICS date (27a), NTN (27b), and transaction status (27c) could populate automatically.
- The NICS response is now only entered when the user chooses to enter it from the Form Assistant.

# Spec: 01 Families

- Feature: 01 Families
- Status: Draft
<!-- Draft = being written. Checked = you checked it against the brief. Done = merged -->

> A spec says WHAT and WHY. Do not write code, file names or libraries here.

## 1. Goal
Volunteers can register families in the system with proper validation, and supervisors can review eligibility based on income per person. This ensures fair ration distribution and prevents duplicate or invalid registrations.

## 2. User stories
- As a volunteer, I want to register a family with the head of family's name, CNIC, phone, area, family size and income, so that the family can be assessed for ration eligibility.
- As a supervisor, I want to see families flagged as 'review' income level, so that I can verify their cases before ration distribution.
- As a volunteer, I want clear error messages when input is invalid, so that I can correct the registration without losing data.

## 3. Rules
- R1: Every family must have the name of the head of the family.
- R2: CNIC must match the format 42101-1234567-1 (5 digits, dash, 7 digits, dash, 1 digit).
- R3: Phone must be 11 digits and start with 03 (e.g., 03001234567).
- R4: Area must be one of: Naya Nazimabad, Orangi, Korangi, Lyari, Malir.
- R5: Family members must be a whole number from 1 to 20.
- R6: Monthly income must be a whole number of rupees.
- R7: The same CNIC cannot be registered twice (uniqueness constraint).
- R8: Income per person is calculated by dividing whole family income by members:
  - up to Rs 8,000 per person: eligible
  - more than Rs 8,000 and up to Rs 12,000: review (supervisor must check; no ration yet)
  - more than Rs 12,000: not eligible
- R9: Never show the full CNIC on the screen. Show it masked as 42101-*******-1.
- R10: If any validation fails, save nothing and show a clear error message.

## 4. Acceptance criteria
- R1-a: Given the user enters a head of family name, when the form is submitted, then the name is stored and the family is created.
- R1-b: Given the user leaves the head of family name empty, when the form is submitted, then no data is saved and an error "Head of family name is required" is shown.
- R2-a: Given the user enters a CNIC "42101-1234567-1", when the form is submitted, then the CNIC is accepted and stored masked.
- R2-b: Given the user enters a CNIC "42101-123456-1" (missing digit), when the form is submitted, then no data is saved and an error "CNIC must be in format 5-7-1 format" is shown.
- R2-c: Given the user enters a CNIC "42101-1234567-12" (extra digit), when the form is submitted, then no data is saved and an error "CNIC must be in format 5-7-1 format" is shown.
- R3-a: Given the user enters a phone "03001234567", when the form is submitted, then the phone is accepted and stored.
- R3-b: Given the user enters a phone "0301234" (too short), when the form is submitted, then no data is saved and an error "Phone must be 11 digits starting with 03" is shown.
- R3-c: Given the user enters a phone "03512345678" (starts with 035), when the form is submitted, then no data is saved and an error "Phone must start with 03" is shown.
- R4-a: Given the user selects area "Korangi", when the form is submitted, then the area is stored.
- R4-b: Given the user selects area "Naya Nazimabad", when the form is submitted, then the area is stored.
- R4-c: Given the user selects area "Orangi", when the form is submitted, then the area is stored.
- R4-d: Given the user selects area "Lyari", when the form is submitted, then the area is stored.
- R4-e: Given the user selects area "Malir", when the form is submitted, then the area is stored.
- R4-f: Given the user selects area "Gulshan", when the form is submitted, then no data is saved and an error "Area must be one of: Naya Nazimabad, Orangi, Korangi, Lyari, Malir" is shown.
- R4-g: Given the user selects area "Invalid Area", when the form is submitted, then no data is saved and an error "Area must be one of: Naya Nazimabad, Orangi, Korangi, Lyari, Malir" is shown.
- R5-a: Given the user enters family members "5", when the form is submitted, then the family is created with 5 members.
- R5-b: Given the user enters family members "0", when the form is submitted, then no data is saved and an error "Family members must be between 1 and 20" is shown.
- R5-c: Given the user enters family members "25", when the form is submitted, then no data is saved and an error "Family members must be between 1 and 20" is shown.
- R5-d: Given the user enters family members "1", when the form is submitted, then the family is created with 1 member.
- R5-e: Given the user enters family members "20", when the form is submitted, then the family is created with 20 members.
- R5-f: Given the user enters family members "21", when the form is submitted, then no data is saved and an error "Family members must be between 1 and 20" is shown.
- R5-g: Given the user enters family members "1.5" (fractional), when the form is submitted, then no data is saved and an error "Family members must be a whole number" is shown.
- R6-a: Given the user enters monthly income "20000", when the form is submitted, then the income is stored.
- R6-b: Given the user enters monthly income "-500", when the form is submitted, then no data is saved and an error "Income must be a whole number of rupees" is shown.
- R7-a: Given the user registers a family with CNIC "42101-1234567-1", when another family tries to register with the same CNIC, then the second registration is rejected with error "CNIC already exists".
- R8-a: Given family has 4 members and income Rs 25000, income per person is Rs 6250, when eligibility is checked, then the family is eligible (<= 8000).
- R8-b: Given family has 4 members and income Rs 40000, income per person is Rs 10000, when eligibility is checked, then the family is review (> 8000 and <= 12000).
- R8-c: Given family has 4 members and income Rs 60000, income per person is Rs 15000, when eligibility is checked, then the family is not eligible (> 12000).
- R8-d: Given family has 1 member and income Rs 8000, income per person is Rs 8000, when eligibility is checked, then the family is eligible (<= 8000).
- R8-e: Given family has 1 member and income Rs 12000, income per person is Rs 12000, when eligibility is checked, then the family is review (> 8000 and <= 12000).
- R8-f: Given family has 1 member and income Rs 8001, income per person is Rs 8001, when eligibility is checked, then the family is review (> 8000 and <= 12000).
- R8-g: Given family has 1 member and income Rs 12001, income per person is Rs 12001, when eligibility is checked, then the family is not eligible (> 12000).
- R9-a: Given a family has CNIC "42101-1234567-1", when the family list is displayed, then CNIC shows as 42101-*******-1.
- R10-a: Given the user enters an invalid CNIC and leaves income empty, when the form is submitted, then no data is saved and a clear error message is shown.
- R10-b: Given the user enters an invalid CNIC and leaves income empty and leaves family members empty, when the form is submitted, then no data is saved and error messages for all invalid fields are shown.

## 5. Edge cases
- Invalid CNIC format (too short, too long, missing dashes): rejected with clear error.
- Invalid phone format (not 11 digits, does not start with 03): rejected with clear error.
- Duplicate CNIC: second registration rejected, error "CNIC already exists".
- Family size boundary: 1 member is eligible, 20 members is valid maximum.
- Family size boundary: 21 members is rejected, error "Family members must be between 1 and 20".
- Income per person boundary: exactly Rs 8000 per person is eligible.
- Income per person boundary: exactly Rs 12000 per person is review.
- Income per person boundary: Rs 8001 per person is review, Rs 12001 per person is not eligible.
- Empty fields: no data saved, all relevant error messages shown.
- CNIC masking: displayed as 42101-*******-1 (seven asterisks with dash before final digit, masking the middle 7 digits).

## 6. Not included
- Deleting or editing families (per CLIENT-BRIEF.md)
- SMS or WhatsApp messages
- Printing or full report generation
- Payment or online fee collection

## 7. Questions and client answers
| Question | Client's answer |
|---|---|
| (Meeting skipped by instructor) | |

## 8. Change log
- v1 (2026-12-14): first version
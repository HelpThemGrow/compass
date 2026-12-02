# Compass – Test Cases

Simple list of what was tested and what should happen. All tests below passed.
No real child data was used. Every test number (Aadhaar, card, PAN) was made up.

---

## 1. Signing in

| # | What we did | What should happen | Result |
|---|---|---|---|
| 1.1 | Opened Compass without signing in | Taken to the sign-in page | Pass |
| 1.2 | Tried to use the app's data directly without signing in | Refused | Pass |
| 1.3 | Opened the sign-in page and the Vibha logo | Both open for everyone | Pass |
| 1.4 | Signed in with a wrong password | "Incorrect email or password", not signed in | Pass |
| 1.5 | Signed in with an email that has no account | Same message as a wrong password (so nobody can guess which emails exist) | Pass |
| 1.6 | Sent a sign-in from another website | Blocked | Pass |
| 1.7 | Signed in with the correct email and password | Signed in | Pass |
| 1.8 | Checked the sign-in cookie | Cannot be read by page scripts; not sent to other sites | Pass |
| 1.9 | Entered a wrong password 6 times | Account locked for 15 minutes | Pass |
| 1.10 | Entered the right password while locked | Still refused until the lock ends | Pass |
| 1.11 | Clicked Sign out | Signed out | Pass |
| 1.12 | Opened a crafted sign-in link that tries to send you to an outside website after signing in | You stay on Compass | Pass |

## 2. Viewer and Editor roles

| # | What we did | What should happen | Result |
|---|---|---|---|
| 2.1 | Viewer opened System status | Allowed | Pass |
| 2.2 | Viewer tried to upload a document | Refused, nothing saved | Pass |
| 2.3 | Viewer tried to delete a document | Refused, file stays | Pass |
| 2.4 | Viewer tried to rebuild the index | Refused | Pass |
| 2.5 | Editor uploaded a document | Saved | Pass |
| 2.6 | Editor deleted a document | Removed | Pass |
| 2.7 | Editor's sign-in was used from another website to delete a file | Blocked | Pass |

## 3. Tampering and account changes

| # | What we did | What should happen | Result |
|---|---|---|---|
| 3.1 | Edited a viewer's cookie to pretend to be the editor | Refused | Pass |
| 3.2 | Damaged the cookie's signature | Refused | Pass |
| 3.3 | Changed a person's role while they were signed in | They are signed out at once | Pass |
| 3.4 | Disabled an account while signed in | Signed out at once; cannot sign in again | Pass |
| 3.5 | Removed an account and added the same email again | The old sign-in does not come back | Pass |

## 4. Audit log (record of actions)

| # | What we did | What should happen | Result |
|---|---|---|---|
| 4.1 | Signed in, failed, got locked, uploaded, deleted, changed roles, signed out | Each action is recorded with who and when | Pass |
| 4.2 | Searched the log for passwords | No passwords in the log | Pass |
| 4.3 | Searched the log for blocked numbers | No card, PAN or password values in the log, only the type of data | Pass |

## 5. Knowledge base: upload, delete, rebuild

| # | What we did | What should happen | Result |
|---|---|---|---|
| 5.1 | Uploaded a new document | Saved straight away; becomes searchable in the background | Pass |
| 5.2 | Uploaded the same file again | Reused the earlier work (no re-processing) | Pass |
| 5.3 | Deleted a file while indexing was running | No error; index updates correctly | Pass |
| 5.4 | Uploaded and deleted several files at the same time | No errors; nothing lost | Pass |
| 5.5 | Deleted a file that was already deleted | Treated as done, no error | Pass |
| 5.6 | Uploaded a file named README.md | Refused (reserved name) | Pass |
| 5.7 | Uploaded an empty, too-large or wrong-type file | Refused with a clear reason | Pass |
| 5.8 | Index files were damaged or missing | Rebuilt automatically | Pass |

## 6. Reading files

| # | What we did | What should happen | Result |
|---|---|---|---|
| 6.1 | Read 4 real Vibha Excel workbooks with the new Excel reader | Same text as the old reader (dates, %, money correct) | Pass |
| 6.2 | Uploaded a "zip bomb" (small file that expands hugely) | Refused safely | Pass |

## 7. Sensitive data: what gets BLOCKED

| # | What we tried | What should happen | Result |
|---|---|---|---|
| 7.1 | Aadhaar number written as 1234 5678 9012 | Blocked | Pass |
| 7.2 | Aadhaar written with dots, double spaces or Hindi digits | Blocked | Pass |
| 7.3 | Aadhaar written run together, next to the word Aadhaar / Aadhar / Adhaar / आधार | Blocked | Pass |
| 7.4 | Card number (Visa, JCB), with spaces, dots or none | Blocked | Pass |
| 7.5 | API key, private key, "password: …", "password is …", DB_PASSWORD=…, a password in a table | Blocked | Pass |
| 7.6 | Personal PAN number | Blocked | Pass |
| 7.7 | Class list table: name + class + roll no. + father's name (6 rows) | Blocked | Pass |
| 7.8 | Same kind of table inside a Word file | Blocked | Pass |
| 7.9 | Same kind of table, tab-separated (pasted from Excel) | Blocked | Pass |
| 7.10 | Table with Indian headings: "Name of Child", "Adm. No.", "Gender (M/F)" | Blocked | Pass |
| 7.11 | Table with Hindi headings (छात्र का नाम, कक्षा, पिता का नाम) | Blocked | Pass |

## 8. Sensitive data: what is ALLOWED (no false alarms)

| # | What we tried | What should happen | Result |
|---|---|---|---|
| 8.1 | Aadhaar-looking number with a wrong check digit | Allowed | Pass |
| 8.2 | A single long transaction number with no mention of Aadhaar | Allowed | Pass |
| 8.3 | Phone numbers with +91 | Not treated as Aadhaar | Pass |
| 8.4 | Years in a row (2019 2020 2021) – tried 100 combinations | Allowed | Pass |
| 8.5 | Card number that fails the card check | Allowed | Pass |
| 8.6 | Policy text such as "Password: minimum 12 characters" or "A password is required" | Allowed | Pass |
| 8.7 | Vibha's own (trust) PAN | Allowed | Pass |
| 8.8 | Table with only 4 rows, a blank template table, or a policy owner table | Allowed | Pass |
| 8.9 | Dates like 12/03/2024 | Allowed | Pass |
| 8.10 | About 55 real Vibha documents (policies, templates, proposals, charters, Excel workbooks, PDF) | Nothing flagged | Pass |

## 9. Sensitive data: WARNINGS (allowed, with a note)

| # | What we tried | What should happen | Result |
|---|---|---|---|
| 9.1 | 3 mobile numbers | Warning shown | Pass |
| 9.2 | 2 mobile numbers | No warning | Pass |
| 9.3 | Bank IFSC code | Warning shown | Pass |
| 9.4 | Fewer than 10 email addresses | No warning | Pass |

## 10. Sensitive data in each part of the app

| # | What we did | What should happen | Result |
|---|---|---|---|
| 10.1 | Uploaded a class list to the knowledge base | Refused with a reason; file never saved | Pass |
| 10.2 | Uploaded a document with phone numbers | Saved, with a warning | Pass |
| 10.3 | Copied a class list straight into the folder (not through the app) | Shown as "not indexed"; never sent to the AI | Pass |
| 10.4 | Asked a question containing a card number | Blocked before anything is sent to the AI | Pass |
| 10.5 | Hid a password in an earlier chat message | Blocked | Pass |
| 10.6 | Hid a card number in an earlier "AI answer" sent with the question | Blocked | Pass |
| 10.7 | Generate description with a personal PAN | Blocked | Pass |
| 10.8 | Verify a document containing a class list | Blocked | Pass |
| 10.9 | Verify a document with phone numbers | Checked, with a warning | Pass |
| 10.10 | Error messages | Say what type of data was found, never the number itself | Pass |
| 10.11 | Temporary screening files | None left behind | Pass |

## 11. Speed and safety of the check

| # | What we did | What should happen | Result |
|---|---|---|---|
| 11.1 | Scanned 1 MB of tricky text (dashes, dots, digits, table lines) | Finishes quickly (under 0.1 second) | Pass |

## 12. Generate

| # | What we did | What should happen | Result |
|---|---|---|---|
| 12.1 | Asked for a document type that points outside the allowed list (e.g. "../rubrics/...") | Refused as "Unknown document type" | Pass |

---

## Not covered by the check (known limits)

- A child's name on its own, or a photo.
- Tables inside PDF files (PDF text loses its columns).
- Any personal data that has no fixed pattern.

Staff must still follow Vibha's data rules: use anonymised or summary data only.

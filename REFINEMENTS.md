# DriveSpace refinements (16 December 2026)

These are the updated project files for review. Replace the corresponding files
in the CARSPACE repository to update the public GitHub Pages site. This archive
has been tested locally; it has not been published to the repository.

- Vehicle Configure links now retain the selected vehicle ID.
- A fourth compare selection shows inline feedback.
- The finance calculator explains empty, negative and too-large deposits.
- Booking blocks dates before today and invalid phone numbers, removes broken
  HTML in step 3, and displays customer names as text.
- Contact confirmation appears under the form button.
- Narrow layouts keep the hero readable, make the comparison table scrollable
  with a hint, and keep form controls inside the phone viewport.

Booking and contact are demonstrations. They do not submit to a server, reserve
an appointment or send an email. The messages now say so clearly.

To preview locally, run `python3 -m http.server 8765` in this folder and open
`http://localhost:8765/`. The screenshots in the separate evidence files were
captured from the updated files in Chromium at desktop and 390px phone widths.

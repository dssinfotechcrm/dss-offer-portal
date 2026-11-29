# DSS Offer Letter Portal

A starter web portal for Data Static Solution. It supports admin sign-in, single employee entry, CSV/XLSX bulk import, editable Word (.docx) generation, private Storage uploads, and saved-letter history.

## Setup

1. Open `config.js`.
2. Add the Supabase Project URL and anon/public key from **Project Settings > API**.
3. Never use the `service_role` or secret key in browser code.
4. Deploy this folder to Vercel.

## Supabase notes

- Auth user must already exist; public signups should remain disabled.
- Tables expected: `public.employees` and `public.offer_letters`.
- Private Storage bucket expected: `offer-letters`.
- RLS policies should restrict rows and files to the authorized admin email.

## Bulk spreadsheet headers

Required: `employee_name`, `offer_date`, `date_of_joining`, `designation`, `department`, `fixed_salary`.

Optional: `joining_deadline`, `process`, `reporting_to`, `incentive`, `maximum_earnings`, `reporting_time`.

Dates should use `YYYY-MM-DD` format for best results.

## Important template note

The generated Word document is an initial editable recreation of the offer-letter content. It does not yet reproduce the uploaded Word file's exact logo, typography, spacing, or signature artwork. The original DOCX master-template merge will be the next refinement.

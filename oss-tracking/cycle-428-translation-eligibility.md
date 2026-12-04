# Cycle 428 — ERPNext #70836

Issue: https://github.com/frappe/erpnext/issues/70836

Source and catalogue verified in cycle 427. Three PR searches returned no matching open PR; absence is not conclusive.

Fresh evidence:
- https://github.com/frappe/erpnext/blob/develop/.github/VOUCHED.td (blob 9a16ee66fd3f6e95925adb041b1ade478d592563): account dumm5141-ui not listed; maintainers/write access are exceptions. Permission API returned 403 resource not accessible by integration, so exception unverified.
- https://github.com/frappe/frappe/issues/38145: restricted community PR process and maintainer approval for small fixes.
- Frappe extractor https://github.com/frappe/frappe/blob/develop/frappe/gettext/extractors/python.py delegates to Babel extract_python, adding context logic. ERPNext babel_extractors.csv does not override Python extraction.
- Fresh local Python 3.13.5 / Babel 2.18.0 raw extraction: _(account["account_type"]) -> account_type; _(account.get("account_type")) -> None; local-variable approach -> None; literal Bank control -> Bank. Bench executable absent. Full framework/catalogue tests not run.

Decision: defer implementation and submission until maintainers indicate willingness or eligibility is independently verified. No request posted, no production code changed. Rotate to Proofline #165 for duplicate screening.

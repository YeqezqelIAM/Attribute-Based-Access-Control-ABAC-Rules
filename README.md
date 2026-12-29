<h1>Attribute-Based Access Control (ABAC) - Rules in Okta </h1>
Created group rules in Okta using user attributes to automatically assign users to the
appropriate groups. By leveraging department-based attributes, access can be managed
consistently and aligned with each user's role within the organization. <br />
<h2>Environments and Technologies Used</h2>
- Okta
<h2>Operating Systems Used </h2>
- Windows 11
<h2>The groups are titled Sales, HR, IT for our Sales, HR, IT departments. All of the rules
automatically assign users to said groups upon Activation.</h2>
<p>
<img width="667" height="362" alt="Screenshot 2026-06-25 171249" src="https://github.com/user-attachments/assets/9f846534-8147-478c-a47e-bc2670636284" 
>


---

## Security objective and validation plan

**Attribute-driven group access.** The lab presents an IAM administrative workflow relevant to secure access and identity operations.

### Existing evidence

The original README describes: Department-based Sales, HR and IT group rules documented. The public rendered README contains 1 image element(s). Preserve original evidence after redaction; this addendum does not claim an additional verified result.

### Enhancement

Add rule matrix, transfer test and exception handling.

### Proposed reproduction and validation

1. Obtain approval for an isolated lab and disposable test accounts.
2. Change a synthetic user's department and check both added and removed memberships.
3. Capture pre-change and post-change state and correlate available audit events with the lab test.
4. Test an unapproved or unsupported case and record whether access is denied or routed for review.
5. Remove only temporary lab-created access/resources after approval; document cleanup.

| Control | Expected | Actual |
|---|---|---|
| Authorized test | Approved scope only | Not run |
| Negative test | Unapproved access not granted | Not run |
| Evidence | Relevant change and outcome traceable | Not run |
| Cleanup | Temporary lab access removed | Not run |

Keep screenshots free of personal identifiers, IPs, tenant IDs, phone numbers, credentials, authentication details and system secrets. Use least privilege. Record real outcomes, not illustrative expected results.

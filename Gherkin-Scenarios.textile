Background:

Given pharmacy with processing invoices for prescriptions
And a patient who is insured
And a insurance co

Scenario 1: Successful Reimbursement Request
Given the pharmacy dispenses for a prescriptions to the patient.
When the pharmacy submit reimbursment request statement to insurance co on the start of every months.
Then insurance co for accepted reimbursment requests.
And the pharmacy add detail to Accounting.


Scenario 2: Partial Rejection of Reimbursement Request
Given the pharmacy dispenses for a prescriptions to the patient.
When the pharmacy submit reimbursment request statement to insurance co on the start of every month.
Then the insurance co partially rejected the reimbursment request statement based on pricing policies
And pharmacy absorb the cost differences in its accounting.


Scenario 3: Complete Rejection of Reimbursement Request
Given the pharmacy dispenses for a prescriptions to the patient.
When the pharmacy submit reimbursment request statement to insurance co on the start of every month.
And the patient is not insuranced
Then the pharmacy must issue invoice to the patiend
And patient is insured a different insurance company.
Then pharmacy resubmit the reimbursement request at another insurance company on the first day of the next month.

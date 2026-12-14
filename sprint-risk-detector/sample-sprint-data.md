# Sample sprint data (synthetic)

Entirely fictional data for practising the Sprint Risk Detector. Sprint: 10 working days, today = day 4.
Sprint Goal: *"Customers can update their payment method without contacting support."*
Team: 6 (Dev-1..Dev-4, QA-1, PO). Median cycle time 4 days. WIP limit 6.

```csv
key,title,status,points,role,days_in_status,blocked,linked_to_goal,added_mid_sprint
PAY-210,Payment method form UI,Done,3,Dev-1,0,no,yes,no
PAY-211,Card tokenisation call,Done,5,Dev-2,0,no,yes,no
PAY-212,Validation rules for expiry,In Review,3,Dev-3,3,no,yes,no
PAY-215,Error states for declined cards,In Review,2,Dev-1,4,no,yes,no
PAY-217,Vendor webhook for card updates,In Progress,5,Dev-4,2,yes,yes,no
PAY-219,Audit log entry on change,In Review,3,Dev-2,3,no,yes,no
PAY-220,Update default method across subscriptions,To Do,8,Dev-3,4,no,yes,no
PAY-221,Accessibility pass,To Do,2,QA-1,4,no,yes,no
PAY-222,Regression test suite update,In Progress,3,QA-1,2,no,yes,no
PAY-223,Refactor billing logger,In Progress,3,Dev-4,3,no,no,no
PAY-224,Marketing banner tweak,In Progress,3,Dev-1,1,no,no,yes
PAY-225,Support macro text,To Do,3,PO,2,no,no,yes
```

test_id,test_case,expected,observed,pass_fail,evidence
T01,Normal input,All 24 records should contain six non-empty fields,All 24 records contain six non-empty fields and unique event IDs,Pass,Manual review of practice-data.csv
T02,Missing or empty input,Missing required fields should be identified,No missing fields found in the supplied dataset; deliberate missing-field test not performed,Not tested,Practice-data.csv manual review
T03,Constraint violation,Values outside accepted constraints should be identified,Official constraints were not supplied; deliberate constraint test not performed,Not tested,Practice-data.csv review

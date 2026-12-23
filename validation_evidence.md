test_id,test_case,input_or_record,expected_result,observed_result,status,evidence_reference
T01,Normal input,24 records in practice-data.csv,Each record should contain six required fields,All 24 records contain six non-empty fields and unique event IDs,Pass,Manual dataset review
T02,Missing input,Missing required field test case,Missing fields should be identified,No missing fields in supplied dataset; deliberate missing-field test not performed,Not tested,Practice-data.csv
T03,Constraint violation,Values in asset service severity event_type and decision,Values outside accepted constraints should be identified,Observed values are consistent with categories present; official constraints unavailable,Not tested,Practice-data.csv


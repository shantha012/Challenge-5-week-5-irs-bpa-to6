# The call's contract (part 3)

What `get_score`'s call to the endpoint promises. Fill each part in your own words, but write the field names exactly as `given/signature.json` lists them (the same file as Tuesday's). That file also says which fields are required.

## Fields in
* filing_status : required
* wages_amt : required
* taxable_interest_amt : required
* other_income_amt : required
* total_income : required
* agi_amt : required
* deduction_amt : required
* deduction_missing : required
* total_tax_amt : required
* withholding_amt : required
* tax_to_agi : required
* deduction_to_agi : required

## Back on success

Status code 200. The score is the first value in the response's predictions list: yes or no.

## Back on failure

In every failure case, get_score returns "no score now" and never a made-up score.

* Bad request, status code 400 (for example, a required field is left out): "no score now".
* Refused call, status code 401 or 403 (the token is missing, wrong or not allowed): "no score now".
* Any other status code that is not 200, such as a 5xx from the endpoint: "no score now".
* No answer in time, with no status code (the call waits at most TIMEOUT_SECONDS, 30 seconds, then times out): "no score now".


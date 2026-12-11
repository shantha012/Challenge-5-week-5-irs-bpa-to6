# Is the endpoint answering? (part 4)

Read these from **Serving > trainer-case-selection > Metrics**, with the time range set to cover your burst (cell 11 prints when it started and ended, in UTC: right after the burst, **Last 30 mins** covers it). Hover over a point to read its value. `calls.json`, written by cell 11, keeps your twenty calls and what came back.

The endpoint is shared and its charts may not show your broken calls: `calls.json` is the record of your own failures.

| Number | Value | Unit |
|---|---|---|
| Request rate (chart: Response rate) |0.017 | per second |
| Error rate (chart: Response error rates; add the 4XX and 5XX lines) |0 | per second |
| Latency P50 (chart: Latency, p50) |21 | ms |
| Latency P99 (chart: Latency, p99) |24 | ms |

Failures I caused on purpose: 3
* Those were:
* call 4, a wrong token, 401;
* call 11, a required field left out, 400;
* call 17, a timeout far too short, no status code.

Share of my unbroken calls that failed: <!-- a percentage; cell 11 prints it --> 0%

Is the endpoint answering as it should, against the limits in README.md? Write yes or no after "Verdict:".

Verdict: Yes

Why: 
0% of my 17 unbroken calls failed, within the 15% limit, and P99 latency is 24 ms, far under 30,000 ms. My 3 failed calls were broken on purpose, so they show my code handling failure, not the endpoint failing

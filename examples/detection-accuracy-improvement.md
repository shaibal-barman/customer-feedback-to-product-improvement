# Detection Accuracy Improvement

## What was happening

Person and vehicle detection was not reliable enough in some real customer environments. The problem was visible through recurring customer cases rather than a single isolated report.

## Where I was involved

I was leading customer operations, so my team was close to the point where customers experienced the issue. My role was to help make the problem clear enough for the technical teams to work on it and to stay involved through validation.

I worked with QA and AI engineers to:

- review real customer scenarios where detection was failing;
- clarify the expected result;
- compare similar cases to understand the pattern;
- support prioritization of the most important problems;
- retest after changes were made;
- check whether the same type of scenario performed better.

## How it moved

```mermaid
flowchart LR
    A[Real customer case] --> B[Clarify the failure]
    B --> C[QA and AI engineering review]
    C --> D[Change and retest]
    D --> E[Validate against customer scenario]
```

## Outcome

Over about six months, person and vehicle detection accuracy improved from roughly **40% to 90%**.

I do not present that result as work done by one person. It was a cross-functional improvement. My contribution was bringing customer context into the process, helping teams understand the real operating problem, and staying involved through testing and validation.

## What mattered most

The useful lesson was simple: the technical fix only mattered if it solved the problem customers were actually experiencing.

---

*This example is intentionally generalized. It contains no confidential customer data, internal model details, or proprietary documentation.*

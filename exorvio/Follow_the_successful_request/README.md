## Follow_the_successful_request

Easy

+20 XP

Inspect this small event log. Submit the flag attached to the one successful validation, not a rejected guess.

events.log
```
Download text
12:00:01 validation status=REJECTED candidate=flag{almost}
12:00:04 validation status=REJECTED candidate=flag{guess}
12:00:08 validation status=ACCEPTED candidate=flag{follow_the_evidence_5d15d798e1}
12:00:09 health status=OK
```

## Flag

```
flag{follow_the_evidence_5d15d798e1}
```
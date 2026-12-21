---
name: verify-media-delivery
description: Check delivery and costs for a metered image or video job after a timeout, retry, or handoff, using the original job identifier.
metadata:
  author: acedatacloud-dev
  version: 1.0.0
  category: automation
  tags: [media, delivery, reconciliation]
---

# Verify Media Delivery

Use this workflow after a client has requested a rendered clip or image set and you need to recover a result, check it, or confirm what was charged. The workflow also works with a manually submitted job that a second operator is taking over.

## 1. Record the agreed deliverable

Capture the client-facing order ID, what was promised, and the limits for the job before opening the provider's console or calling an API.

| Field | Example |
| --- | --- |
| Order | `sample-menu-042` |
| Deliverable | One vertical clip about a fictional café menu item |
| Acceptance | English captions, 9:16, approximately 20 seconds |
| Included changes | One caption correction before the approval deadline |
| Cost ceiling | Set by the client or operator in the provider's billing unit |
| Artifacts | Draft MP4 and a record of the approved caption text |

Use a local order reference that contains no client contact information. If a project produces multiple assets, record the requested count and the expected dimensions or aspect ratios.

## 2. Identify the original job

Recover the provider's original job ID from the creation receipt, workflow execution record, or job history. Link it to the order. Some providers return both a job ID and a request trace. Save both, but use the identifier the documented lookup operation expects.

When a create request timed out without an ID, search the existing history or use the provider's supported idempotency lookup before considering another create request. An empty response and an uncreated job are different states. If you cannot establish which applies, record the order as awaiting reconciliation and stop the workflow there.

## 3. Read a bounded set of job updates

Query by the same ID. Use the provider's polling interval and record when polling should end. Treat its documented terminal states as authoritative. A processing stage labeled `rendering` or a progress display of `100%` can still precede the final result.

| Observed result | Next action |
| --- | --- |
| Queued or running | Poll the same job within the allotted window |
| Temporary lookup error | Retry the lookup according to the provider's retry guidance |
| Polling window expired | Record the job ID and next lookup time for a handoff |
| Terminal failure | Record the error and reconcile any usage line before quoting another attempt |
| Terminal success without a usable artifact | Record that the job succeeded but delivery remains incomplete |
| Terminal success with an artifact | Verify the actual deliverable in the next step |

## 4. Verify what will be delivered

1. Open the downloaded artifact or authorized output URL. Confirm that a video plays and an image opens.
2. Compare the actual dimensions, duration, and number of outputs with the order. Inspect the version the client will receive after any transcoding or export.
3. Check factual details such as the displayed product name, on-screen price, captions, and language against the approved brief.
4. Record any approved variance before closing the order. For a requested revision, capture the change and its cost separately from the original job.

## 5. Reconcile usage and labor

Record the provider's actual usage line with its unit and date. Keep a service invoice, a provider usage record, and review labor as separate fields. Calculate margin only when the provider charge and labor estimate are both available in the invoice currency. Otherwise show which field is pending and keep the original unit.

A fixture order with a $40 service fee, $5 settled rendering charge, and 30 minutes of review labor valued at $20 per hour has a direct contribution of $25 before overhead. A pending rendering charge leaves the contribution provisional.

## Example handoff record

Use one record per original job. Attach child job records for revisions, and update the same handoff when a running job reaches a terminal state.

```yaml
order_id: sample-menu-042
job_id: fixture-media-01
requested_output: one 9:16 draft with English captions
observed_at: 2026-01-10T11:20:00Z
provider_state: running
next_lookup_at: 2026-01-10T11:25:00Z
next_lookup_owner: rendering operator
artifact_check: pending
caption_check: pending
usage: pending
invoice: record separately
```

Record a set of assets per output: expected size, actual size, file name, validation result, and relevant fee. When only part of a set succeeds, do not use the requested count as the delivery count. Quote a new job only for the missing items after checking how partial results were billed.

### Revision linkage

| Revision field | What to record |
| --- | --- |
| Parent job | Provider ID that produced the approved starting asset |
| Change | The requested adjustment and the latest brief version |
| New job | Provider ID for the approved revision, when assigned |
| Before and after | File names or references for both delivered versions |
| Comparison | Pass or fail for the requested change and for unaffected acceptance criteria |

Keep the original asset until the replacement has passed review. A revision that fixes captions but changes a product price fails the unchanged price check.

## Offline exercise

Run the example with Python 3.10 or later. It uses local fixtures and deliberately returns a progress value of 100 before completion. The helper models one limited batch of lookups, with the caller responsible for scheduling subsequent lookups and checking the artifact.

```python
def reconcile(job_id, responses):
    if not job_id:
        return "recover-original-id", None

    for response in responses:
        if response["job_id"] != job_id:
            raise ValueError("lookup returned a different job")

        status = response["status"]
        if status == "succeeded":
            artifact = response.get("artifact")
            return ("inspect-artifact", artifact) if artifact else ("missing-artifact", None)
        if status == "failed":
            return "review-failure", response.get("error")

    return "check-again", None


fixture_id = "fixture-media-01"
running = {"job_id": fixture_id, "status": "running", "progress": 100}
done = {"job_id": fixture_id, "status": "succeeded", "artifact": "fixture.mp4"}
failed = {"job_id": fixture_id, "status": "failed", "error": "render error"}

assert reconcile(None, []) == ("recover-original-id", None)
assert reconcile(fixture_id, [running]) == ("check-again", None)
assert reconcile(fixture_id, [running, done]) == ("inspect-artifact", "fixture.mp4")
assert reconcile(fixture_id, [failed]) == ("review-failure", "render error")
assert reconcile(fixture_id, [{**done, "artifact": None}]) == ("missing-artifact", None)
try:
    reconcile(fixture_id, [{**done, "job_id": "different-job"}])
except ValueError:
    pass
else:
    raise AssertionError("a different job must never be accepted")
```

## Score the handoff

Give one point for each item that another operator can verify from the handoff:

- The original job ID is tied to the agreed order and deliverable.
- The last observed provider state and time are recorded.
- Any timeout has a defined next lookup action using the original job ID.
- A terminal success is accompanied by evidence that the delivered artifact meets the agreed checks.
- Metered usage, labor, and the client invoice are identifiable in separate fields.

For a completed delivery, resolve every missing item before treating the order as closed. For an in-progress handoff, mark the artifact and settlement checks pending and include who owns the next lookup.

## Common mistakes

- Retrying a create call when the missing step was looking up the submitted job.
- Closing the order when the provider reports success but the requested output is missing.
- Mixing estimated credits, settled credits, and customer revenue in one total.
- Sending a temporary URL to a client without checking its access and expiry.

The [Maestro API guide](https://docs.acedata.cloud/en/guides/maestro/maestro_videos) is one worked service reference for a metered video API. The [Chinese studio guide](https://docs.acedata.cloud/zh-Hans/use-cases/branded-ai-business-guide) describes a small client delivery and separates service charges from platform costs. Both are published by the Ace Data Cloud team that contributed this skill.

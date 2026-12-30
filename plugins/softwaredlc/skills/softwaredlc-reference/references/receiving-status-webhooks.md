<!-- Generated from the SoftwareDLC public reference corpus. Do not edit. -->
# Receiving status webhooks

Reference ID: `receiving-status-webhooks` · Version: 2026-12-03 · Topics: workflow

How your own server receives, verifies and answers the signed status webhook Maintain sends when a support issue's status changes.

## What is sent

Section ID: `what-is-sent` (overview)

Status webhooks tell your own server whenever a support issue in a project changes status, so your help desk or customer messages can follow Maintain's triage.
Owners and admins add endpoints on the Organization Maintain page, at most five per project. Status webhooks are available to organizations SoftwareDLC has turned them on for.
Each delivery is one HTTPS POST with a JSON body of type `maintain.issue.status_changed`, signed with the endpoint's secret. A test event an owner or admin sends has type `maintain.webhook.test`, names no issue, and needs only a 2xx answer.
The body holds ids, statuses and times only: the event, organization, project and issue ids, the issue revision, its creation channel, external reference and requester external user id, the from and to status, the resolution reason, the kept issue id after a merge, and the change, creation, resolved and closed times. It never holds a title, description, note, name, email or assignee.

## Verify every delivery

Section ID: `verify` (workflow)

Deliveries follow the Standard Webhooks format, so any Standard Webhooks library verifies them with the endpoint secret.
The headers are `webhook-id` (the event id, the same on every attempt and resend: use it as the idempotency key), `webhook-timestamp` (Unix seconds, fresh on every attempt) and `webhook-signature` (space-separated `v1,<base64>` entries).
Keep each `webhook-id` you have processed for at least 30 days, since a resend of the last 30 days repeats the original `webhook-id`, and skip one you have seen.
Each signature entry is HMAC-SHA256, keyed with the base64-decoded part of the secret after `whsec_`, over `<webhook-id>.<webhook-timestamp>.<raw body>`. Accept the delivery when any entry matches, and refuse a timestamp more than five minutes from your clock.
The secret is shown once, when the endpoint is added or its secret is rotated. Rotating makes a new current secret; unless the old one was marked exposed, it stays as the previous secret and also signs for 24 hours, so two entries arrive. Keep both on your server, accept either, and drop the previous secret once those 24 hours end.
The `SDLC-API-Version` header names the API version the body was rendered for. Each endpoint is pinned to the version current when it was added.

## Read the body

Section ID: `read` (definitions)

`from_status`, `to_status`, `resolution_reason`, `kept_issue_id`, `revision` and `occurred_at` describe the change itself. The other fields are the issue's values when the attempt is sent, so two attempts of one `webhook-id` can differ there.
`revision` grows with every write to the issue, not only status changes, so gaps are normal and a missed delivery cannot be told from one: apply an event only when its `revision` is higher than the highest you have applied for that issue, and ignore older ones.
An event can change only the resolution reason or the kept issue, so `from_status` can equal `to_status`. After a merge the duplicate's last event names the kept issue in `kept_issue_id`; later events come from the kept issue.
Ignore unknown fields. Status, creation channel and resolution reason may gain values; a breaking change comes as a new API version.

## What to tell the reporter

Section ID: `reporter` (definitions)

To show a reporter the same status as the Hosted issue form: `open` and `triaged` are Received; `escalated` and `waiting_on_fix` are In progress; `resolved` and `closed` are Resolved, with the outcome the `resolution_reason` names.
A change between two statuses shown the same way, such as `open` to `triaged`, changes nothing the reporter sees.

## Answer and retries

Section ID: `answer` (boundaries)

A 2xx answer within 10 seconds delivers. Answer before doing slow work. Redirects are never followed and count as failures.
Deliveries arrive at least once, and can arrive out of order or more than once. A failed attempt is retried after 1, 5, 30, 120, 360, 720 and 1440 minutes, so the eighth and last attempt comes about 44 hours after the first.
Owners and admins are emailed when an endpoint has failed for 6 hours with no success, and an endpoint still failing after 72 hours is turned off. Once your server is fixed, an owner or admin can resend its failed and cancelled deliveries of the last 30 days, each with its original `webhook-id`.
Status changes made while an endpoint is off, while Maintain is off for the organization, or while the project is hidden for deletion are never sent, and a resend cannot send them.

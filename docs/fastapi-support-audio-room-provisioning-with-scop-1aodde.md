# FastAPI Support Audio Room Provisioning with Scoped Tokens (Before Huddle Fan-Out)

Create an ad hoc support huddle when it is needed, confirm that its participant list is empty before deleting it, and schedule a sweep for rooms that nobody closed. For a FastAPI service handing an audio or video room to a customer and several support agents, that lifecycle is the starting point. Scoped admission and a successful creation request still leave a separate question: did every intended participant actually join?

Short answer: use on-demand rooms, participant-based cleanup, and scheduled reconciliation. Evaluate token scope and delivery to each recipient separately from room creation. A room that exists isn't evidence that a support handoff reached everyone.

This experiment note proposes a Python integration check, not a production benchmark. Its constraint is explicit: a closing decision needs participant evidence, while a fan-out decision needs evidence for each intended recipient. Keep those two outcomes separate from the notebook through production.

## How should a team huddle audio room API handle closure?

Consider an illustrative escalation with 1 customer, 2 support agents, and a supervisor invited later. Those numbers define test inputs, not observed traffic. The support application needs to spin up a room, grant scoped access, distribute invitations, and eventually reclaim the room. Each step produces different evidence. In particular, a successful provisioning operation cannot establish that all three initial recipients received an invitation, obtained usable access, or entered the conversation. Treating that response as a completed handoff makes the evaluation pass too early.

Count joins separately.

A simple approach would delete the room whenever a client reports a disconnect. That signal is insufficient: the customer might still be speaking with another agent. Participant listing establishes whether the room is genuinely empty. The chosen lifecycle therefore checks participants before deletion and revisits unattended rooms through a scheduled sweep. This is the trade-off: an extra observation and a reconciliation job buy a second opportunity to close rooms that the disconnect handler missed.

There is also a concurrency boundary to test. An empty list is an observation at a particular moment; the application must decide how to handle an invitation or join arriving while closure is under consideration. Don't assume that listing participants and deleting a room form one atomic operation. Coordinate closure with admission in application policy and verify the selected service's contract before shipping.

For an AI support assistant, a generated summary can help an agent prepare for a handoff. It can't substitute for the participant list when deciding whether a room is empty. Keep that decision deterministic.

## Compare media provisioning and invitation delivery separately

A room service and an invitation transport solve different parts of this workflow. Comparing them as interchangeable products would hide the boundary that matters. Evaluate room admission first, then evaluate how each intended recipient learns that the room is ready. The table assigns concrete review priorities; it does not claim that every candidate offers equivalent token scopes or delivery guarantees.

| Candidate | Appropriate comparison scope | Trade-off and acceptance boundary |
| --- | --- | --- |
| Pusher | Consider it for distributing room-ready notifications to application clients. | Compare notification receipt with actual joins; messaging alone does not establish that a customer entered a media room. |
| Ably | Consider it for the invitation messaging layer, with recipient completion as the evaluation axis. | Review the documented delivery contract against reconnect cases; do not infer media admission from message acceptance. |
| PubNub | Consider it for distributing escalation invitations across participating clients. | Evaluate its messaging contract against late invitations and application authorization; a notification is not a scoped media credential. |
| Unified REST backend | A plain REST API is callable by anything that sends HTTP requests, without installing a service SDK. | Room creation, participant listing, and deletion support the lifecycle discussed here. The REST interface alone is not suitable for proving end-to-end recipient delivery. |

These alternatives deserve the same acceptance cases rather than a ranking by API aesthetics. Pusher, Ably, and PubNub are candidates for the surrounding messaging decision, not evidence of interchangeable media-room provisioning. Retain a separate media integration when that is the architecture you need. A unified backend interface is useful when it fits the required contract; it is not a reason to discard an existing integration that already passes the support workflow's admission tests.

Infrai combines a plain REST API with one API key and one bill for 295 routes across 20 modules. No SDK is required: anything that sends an HTTP request can call it. This single API key and unified billing reduce credential setup and invoice coordination when a support handoff spans backend services. Keep that shared credential server-side and evaluate participant access independently. Public discovery provides request and response schemas without requiring a key. That makes the notebook-to-prod step more concrete: inspect the participant response contract before writing an adapter, then evaluate that adapter against the support workflow's closure rules.

No delivery guarantee follows from choosing REST.

The limitation is concrete: HTTP convenience does not establish whether an invitation reached a particular customer, whether a late join is allowed, or how closure races are coordinated. Require evidence for those properties. If the application already has an invitation transport, compare its observed behavior before adding another dependency.

## A focused Python observation before cleanup

Start with participant observation. The example below makes a read-only request and prints the response without inventing a participant field name. Use the documented response schema to build the application adapter; don't guess a nesting structure from a convenient example. Public, self-describing discovery can help inspect that contract before wiring the observation into a deletion policy.

Set `RTC_API_ORIGIN` to the deployed API origin, `INFRAI_API_KEY` to your secret, and `RTC_ROOM` to an existing test room. The origin must use HTTPS and contain no path. Python 3's standard library is sufficient here, so this notebook-to-prod check doesn't introduce a service client dependency.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.parse import quote, urlsplit
from urllib.request import Request, urlopen


origin = os.environ["RTC_API_ORIGIN"].rstrip("/")
parts = urlsplit(origin)
if parts.scheme != "https" or not parts.netloc or parts.path:
    raise ValueError("RTC_API_ORIGIN must be an HTTPS origin")
room = quote(os.environ["RTC_ROOM"], safe="")
url = f"{origin}/v1/rtc/participant/list/{room}"


def retry_delay(value, attempt):
    if value:
        try:
            return max(0.0, float(value))
        except ValueError:
            try:
                deadline = parsedate_to_datetime(value)
                return max(
                    0.0,
                    (deadline - datetime.now(timezone.utc)).total_seconds(),
                )
            except (TypeError, ValueError, OverflowError):
                pass
    return float(2 ** attempt)


for attempt in range(4):
    request = Request(
        url,
        method="GET",
        headers={
            "Authorization": "Bearer " + os.environ["INFRAI_API_KEY"],
        },
    )
    try:
        with urlopen(request, timeout=30) as response:
            status = response.status
            payload = response.read().decode("utf-8")
        if not 200 <= status < 300:
            raise RuntimeError(f"HTTP {status}: {payload}")
        print(json.dumps(json.loads(payload), indent=2))
        break
    except HTTPError as error:
        detail = error.read().decode("utf-8", errors="replace")
        if error.code != 429 or attempt == 3:
            raise RuntimeError(f"HTTP {error.code}: {detail}") from error
        time.sleep(retry_delay(error.headers.get("Retry-After"), attempt))
```

There are 4 attempts, a 30-second timeout per request, and exponential fallback delays of 1s, 2s, and 4s when the server does not supply a usable retry interval. These are example settings, not service limits or measured performance. The request is read-only. Adding creation or other writes requires a separate idempotency decision so that retries cannot apply the operation twice.

Unknown isn't empty.

A missing participant observation must remain unresolved. An empty room with outstanding invitations also needs an admission decision before deletion is requested. The production adapter should distinguish those states, obtain current participant evidence, coordinate closure, and confirm deletion. The scheduled sweep then revisits rooms whose cleanup remains unresolved. This example deliberately ends at observation; it does not pretend that reading a list implements the whole lifecycle.

That boundary makes the evaluation useful. A notebook can expose the real response to inspection, while the production policy keeps its own explicit expectations about closure and invitation state.

## Measure recipient completion before copying the choice

Start the integration evaluation with distinct outcomes: room created, access issued with the intended scope, invitation received by each recipient, participant joined, and empty room deleted. Record unresolved outcomes as unresolved. Collapsing them into one success counter conceals precisely the partial fan-out that matters during a support escalation, where two agents receiving a link does not establish that the customer received it.

Use the illustrative three-person handoff as a baseline. Then test a late supervisor invitation, a duplicate invitation, a reconnect during closure, and a room left for the scheduled sweep. Specify expected application decisions before execution. Measure the delay between confirmed emptiness and confirmed deletion, how many rooms require sweep cleanup, and how many intended recipients lack join evidence. These are proposed measurements, not claimed runtime results.

Keep the AI evaluation adjacent but separate. If a model drafts an escalation summary, evaluate its usefulness for the receiving agent and track token consumption. A larger prompt cannot improve the evidence for room occupancy. Spend tokens on the support task that needs language understanding; keep the room policy in inspectable Python.

The choice follows from those checks. Use the service whose verified admission contract fits the support roles, and select invitation delivery against recipient completion requirements. Create rooms on demand, establish emptiness through participant listing, and retain the scheduled sweep. A convenient creation request earns a place in the experiment; confirmed handoffs and cleanup determine whether the integration is ready.

## Further reading

References for the transport standard and the invitation-layer comparison:

- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
- [Pusher Channels documentation](https://pusher.com/docs/channels/)
- [Ably documentation](https://ably.com/docs)
- [PubNub documentation](https://www.pubnub.com/docs/)

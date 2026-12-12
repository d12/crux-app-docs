---
sidebar_position: 4
description: "Subscribe to events on Crux with webhooks."
className: api-docs-wide
toc_max_heading_level: 4
---

# Webhooks

Crux can emit webhooks for certain events. This allows you to develop integrations with Crux that are notified when certain events occur.

## Webhook Types

We have two types of webhook types, `user` and `gym` webhooks.

User webhooks pertain to your own user and are triggered when you do different things on Crux. You can only register user webhooks for yourself.

Gym webhooks pertain to a specific gym and can be triggered by anyone at the gym. There are two ways to have one:

- **Owned by the gym.** Gym admins register these in the gym's settings, and they're managed by all of the gym's admins.
- **Owned by you.** Anyone can register a gym webhook of their own for a gym they've opened in Crux (and, for a private gym, are still allowed to see). It belongs to you: it's listed with your webhooks, not in the gym's settings. It only receives what you could see in the app, so not other climbers' draft climbs or sends by climbers who hide their profile.

A registration's `owner_type` says who owns it, and its `scope_type` says where its events come from (`User` for your own events, `Gym` for a gym's, with the gym in `gym_url_slug`).

## Registering a webhook

**In the app:** to register a webhook of your own, head to the user settings and tap `User webhooks`, then choose whether it gets **My activity** or the events at one of your gyms. To register a gym-owned webhook, head to the gym settings and tap `Gym webhooks`.

**With the API:** register a webhook of your own with your API key, without anyone opening the app:

```bash
# Your own events
curl -X POST https://www.cruxapp.ca/api/v1/webhook_registrations \
  -H "Authorization: Bearer $CRUX_API_KEY" -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/crux", "event_type": "climb.sent"}'

# A gym's events
curl -X POST https://www.cruxapp.ca/api/v1/webhook_registrations \
  -H "Authorization: Bearer $CRUX_API_KEY" -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/crux", "event_type": "climb.deactivated", "gym_slug": "your-gym"}'
```

The response is the new registration, including its `signing_secret`. Delete one with `DELETE /api/v1/webhook_registrations/:id`, and list yours with `GET /api/v1/users/me/webhook_registrations`. See the [API reference](/docs/api-documentation/api-reference.md) for details.

Webhooks must be registered with a publicly accessible http or https endpoint. URLs that point at private, loopback or other internal addresses (`localhost`, `10.x.x.x`, `192.168.x.x`, `169.254.169.254`, `fc00::/7` and the like) aren't accepted, and a delivery is refused if the host resolves to one.

Each webhook has a **signing secret**. Copy it from the webhook list (the key icon), or read it as `signing_secret` from the [webhook_registrations](/docs/api-documentation/api-reference.md) APIs.

## Webhook Delivery

Webhook events are delivered via POST request to the URL you provided. The body of the request will be a JSON object containing the event data.

Return any 2xx response to acknowledge receipt of the webhook. If you don't, the delivery is retried up to 3 times before failing.

All webhook deliveries have a timeout of 5 seconds. Redirects aren't followed.

Each delivery is sent with these headers:

| Header | Value |
|---|---|
| `Content-Type` | `application/json` |
| `User-Agent` | `Crux-Webhooks` |
| `X-Crux-Delivery-Id` | The delivery's ID. The same ID is sent again if the delivery is retried. |
| `X-Crux-Signature` | `t=<unix time>,v1=<signature>` (see below) |
| `X-Crux-Test` | `true`, only on test deliveries (see below) |

### Test deliveries

To check your endpoint, send a test delivery with `POST /api/v1/webhook_registrations/:id/test`. It's signed, sent and retried like any other delivery, and shows in the registration's `recent_deliveries`, but its `event_type` is `webhook.test`, its `test` field is `true` and it has an `X-Crux-Test: true` header. Its `payload` is a small placeholder, not an event, so skip test deliveries in your event handling:

```bash
curl -X POST https://www.cruxapp.ca/api/v1/webhook_registrations/123/test \
  -H "Authorization: Bearer $CRUX_API_KEY"
```

## Verifying deliveries

Anyone can send a request to your endpoint, so check the `X-Crux-Signature` header before trusting a delivery:

1. Split the header on `,` into `t` (a Unix timestamp) and `v1` (the signature).
2. Compute the HMAC-SHA256 of `<t>.<raw request body>` with your webhook's signing secret, as a lowercase hex string. Use the raw body exactly as received, before parsing the JSON.
3. Compare it with `v1` in constant time.
4. Reject the delivery if `t` is more than a few minutes old, so a captured request can't be replayed later.

```js
// Node.js (Express): app.post("/crux", express.raw({ type: "application/json" }), handler)
const crypto = require("crypto");

function verifyCruxSignature(rawBody, header, secret, toleranceSeconds = 300) {
  const parts = Object.fromEntries(header.split(",").map((part) => part.split("=", 2)));
  const timestamp = Number(parts.t);
  if (!timestamp || !parts.v1) return false;
  if (Math.abs(Date.now() / 1000 - timestamp) > toleranceSeconds) return false;

  const expected = crypto.createHmac("sha256", secret).update(`${parts.t}.${rawBody}`).digest("hex");
  return expected.length === parts.v1.length &&
    crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(parts.v1));
}
```

```python
# Python
import hashlib, hmac, time

def verify_crux_signature(raw_body: bytes, header: str, secret: str, tolerance_seconds: int = 300) -> bool:
    parts = dict(part.split("=", 1) for part in header.split(",") if "=" in part)
    if "t" not in parts or "v1" not in parts or not parts["t"].isdigit():
        return False
    if abs(time.time() - int(parts["t"])) > tolerance_seconds:
        return False
    expected = hmac.new(secret.encode(), parts["t"].encode() + b"." + raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, parts["v1"])
```

```ruby
# Ruby
require "openssl"

def verify_crux_signature(raw_body, header, secret, tolerance_seconds: 300)
  parts = header.to_s.split(",").to_h { |part| part.split("=", 2) }
  timestamp = parts["t"].to_s
  return false unless timestamp.match?(/\A\d+\z/) && parts["v1"]
  return false if (Time.now.to_i - timestamp.to_i).abs > tolerance_seconds

  expected = OpenSSL::HMAC.hexdigest("SHA256", secret, "#{timestamp}.#{raw_body}")
  OpenSSL.fixed_length_secure_compare(expected, parts["v1"]) rescue false
end
```

## Delivery Introspection

We do not currently have a UI to view details about webhook deliveries. You can view details about recent delivery attempts via the [webhook_registrations](/docs/api-documentation/api-reference.md) APIs however. A failed delivery's `error` is a short reason (for example `HTTP 500`, `Timed out` or `Refused: …`); your endpoint's response body isn't recorded.

## Available Webhook Events

<!-- BEGIN AUTOGENERATED WEBHOOKS -->

## Gym Events

#### `climb.activated`
>
>This event is triggered when a climb is made active on a gym wall, including when the active climb is made active again (at another angle, on an adjustable wall: `active_climb_angle` in the payload is the new angle).
>
>Returns a [WebhookDelivery](/docs/api-documentation/api-reference.md#webhookdelivery) object with a `payload` field of type [Climb (full)](/docs/api-documentation/api-reference.md#climb-full).
>
#### `climb.created`
>
>This event is triggered when any climb is created at the gym.
>
>Returns a [WebhookDelivery](/docs/api-documentation/api-reference.md#webhookdelivery) object with a `payload` field of type [Climb (full)](/docs/api-documentation/api-reference.md#climb-full).
>
#### `climb.deactivated`
>
>This event is triggered when a climb stops being the active climb on a gym wall: it was deactivated, or another climb was activated in its place. On an adjustable wall, also when the active climb is made active again at another angle (`climb.activated` follows, with the new angle). `active_climb_angle` is null in this payload.
>
>Returns a [WebhookDelivery](/docs/api-documentation/api-reference.md#webhookdelivery) object with a `payload` field of type [Climb (full)](/docs/api-documentation/api-reference.md#climb-full).
>
#### `climb.sent`
>
>This event is triggered when any climb at the gym is sent by any climber.
>
>Returns a [WebhookDelivery](/docs/api-documentation/api-reference.md#webhookdelivery) object with a `payload` field of type [Send (full)](/docs/api-documentation/api-reference.md#send-full).
>
#### `climb.updated`
>
>This event is triggered when any climb is updated at the gym.
>
>Returns a [WebhookDelivery](/docs/api-documentation/api-reference.md#webhookdelivery) object with a `payload` field of type [Climb (full)](/docs/api-documentation/api-reference.md#climb-full).
>
#### `gym_wall.created`
>
>This event is triggered when a gym wall is created at the gym.
>
>Returns a [WebhookDelivery](/docs/api-documentation/api-reference.md#webhookdelivery) object with a `payload` field of type [GymWall](/docs/api-documentation/api-reference.md#gymwall).
>
## User Events

#### `climb.created`
>
>This event is triggered when a climb is set by the user.
>
>Returns a [WebhookDelivery](/docs/api-documentation/api-reference.md#webhookdelivery) object with a `payload` field of type [Climb (full)](/docs/api-documentation/api-reference.md#climb-full).
>
#### `climb.sent`
>
>This event is triggered when a climb is sent by the user.
>
>Returns a [WebhookDelivery](/docs/api-documentation/api-reference.md#webhookdelivery) object with a `payload` field of type [Send (full)](/docs/api-documentation/api-reference.md#send-full).
>
#### `climb.viewed`
>
>This event is triggered when a climb is viewed by the user in the Crux app. Specifically, the event is triggered when the user taps on a climb in the climb directory or a climb list to view it.
>
>Returns a [WebhookDelivery](/docs/api-documentation/api-reference.md#webhookdelivery) object with a `payload` field of type [Climb (full)](/docs/api-documentation/api-reference.md#climb-full).
>
<!-- END AUTOGENERATED WEBHOOKS -->




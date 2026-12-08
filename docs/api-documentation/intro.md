---
sidebar_position: 1
description: "Introductory information about the Crux API."
---

# Introduction

The Crux API is a RESTful API that allows you to interact with the Crux platform. It's still fairly new, so expect some inconsistencies and frequent updates.

## Authentication

All requests must be authenticated via a Bearer token. Please see the [authentication](/docs/api-documentation/authentication.md) page for more information.

## Rate Limiting

The Crux API has a rate limit of 600 requests per minute per API key. Please reach out if you require a higher rate limit.

## Which gyms your key can reach

Your API key can reach a gym's data (the gym, its walls, wall photos, holds, climbs and lists) when you're one of the gym's admins, or when you've opened the gym in the Crux app. Gyms you administer are never limited. Of the gyms you've only opened, your key can reach up to 2 in any 24 hours. Other requests get a `403` with an `error` explaining why.

If you're building an integration that works with many gyms (an LED board, for example), please reach out and we can raise these limits for you.

## Versioning and Breaking Changes

The API is currently in "beta" and has no versioning or breaking change policy. A versioning scheme and breaking change policy will be introduced once the dust settles.

That said, we'll do our best to avoid breaking changes. All breaking changes and API updates will be announced in the #api-platform channel of the [Discord](https://discord.com/invite/ypt6e9HBVC).

When there's a better way to get something, we mark the old field as deprecated in the reference. Deprecated fields keep working.

## Walls, holds and creating climbs

You can fetch the holds on a gym wall and create climbs from them. Please see the [walls, holds and creating climbs](/docs/api-documentation/walls-and-holds.md) page for more information.

## Webhooks

We support webhook events for subscribing to different events on Crux. Please see the [webhooks documentation](/docs/api-documentation/webhooks.md) for more information.

## Feature requests

If you need another API or webhook to make your integration possible, please reach out either on [Discord](https://discord.com/invite/ypt6e9HBVC) or via email at [nat@cruxapp.ca](mailto:nat@cruxapp.ca).


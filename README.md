# SpicyChat Archive — Data Mirror

Copy-only distribution of eligible public Archive metadata for QoL and other DragonScript consumers. The [Archive](https://github.com/drachescript/spicychat-archive) remains authoritative; this repository is not a crawler, and does not read or write R2.

## Status

Initialized. Data is not available until a reviewed release has been published.

Each release will contain a versioned `manifest.json` and gzip JSONL ID shards named `00.jsonl.gz` … `ff.jsonl.gz`. Identify a shard using the first two hex digits of SHA-256 of the lowercase chatbot UUID. Read the manifest before downloading; absent shards and IDs are not proof of deletion. Verify SHA-256 and byte counts before use. Cache immutable release assets by release tag and digest.

Pilot fields: public chatbot ID, source, observedAt, native creation/publication dates where available, nativeUpdatedAt (null), official tags, controlled theme candidates and message count. No raw creator text, private content, personal data, preferences, reviews, conversations or telemetry.

Coverage is partial and observations are not live visibility verification. Dates never substitute Archive observation for native dates. Use native/Archive API fallback to verify public visibility. Lorebook, group and relationship projections are not yet part of this pilot.

Companion: [Archive Intelligence](https://github.com/drachescript/spicychat-archive-intelligence). Both manifests must match snapshot ID and source manifest digest for combined usage.

See [source contract](https://github.com/drachescript/spicychat-archive/blob/main/docs/qol-data-mirror.md). No redistribution license for third-party creator content is implied.

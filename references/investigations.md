# Worked investigations

Both cases are invented. Use their evidence discipline and adapt the scale to the user’s material. Never copy these sample findings into a real report.

## A release marked successful

### Case assessment

**The release reached one instance. Fleet-wide completion is unverified.** Confidence is high about that gap. Mixed versions are the leading explanation for intermittent old responses, with moderate confidence.

### Evidence and chronology

| Ref | Supplied record, UTC | Limit |
|---|---|---|
| E1 | 09:00 release job reports “v42 complete” after a green probe to instance A. | The excerpt contains one probe. |
| E2 | 09:01 team chat and status page both announce v42. | Both notifications link back to E1. |
| E3 | 09:03 request 71 returns the new text. Request 72, same path, returns the old text. | No response headers, instance ID or user context. |
| E4 | The service inventory lists A and B. | The inventory does not establish which instances served traffic. |

### Overlooked clue

The success signal names A. The claim about the whole service is broader than the check. B’s absence from the excerpt cannot establish that its update failed.

### Competing explanations

| Rank | Account | Support and challenge | Expected observation |
|---|---|---|---|
| 1 | Mixed versions | E1 covers one of two listed instances. E3 fits, but no request has been linked to B. | The same inputs produce different results by serving build. |
| 2 | Cached response | E3 fits different cache histories. Cache use is unverified. | Old response is a cache hit, with fresh responses correct on both instances. |
| 3 | Different request context | Same path can carry different settings. E3 lacks context. | With the same build and fresh data, the result follows a flag or request attribute. |

### Reconstruction and limits

A passed a probe. Two announcements inherited that result. A later pair of requests diverged. If both reached the same build, the mixed-version account weakens. None of these excerpts identifies a failed deployment step.

### Next steps

1. Compare existing traces for 71 and 72 by serving instance, build, cache status and relevant non-sensitive request attributes. Different builds favor a partial release. One cached old result favors caching. Matching fresh builds shift attention to request context. Missing trace fields leave the tie open.
2. Verify the release against every active instance and compare equivalent requests through the normal serving path. Preserve logs before any change.

**New evidence.** Both traces show v42. Request 72 is a cache hit for an object created before 09:00. Request 71 is a miss.

**Revision.** Promote caching for this pair. Retire a difference in serving builds as the cause of this pair. Check the cached object’s contents, age policy and expected refresh event before attributing the cause to a failed refresh. Fleet-wide status remains a separate question.

## A parcel missing from the lobby

### Case assessment

**The photo supports delivery to a shelf. The building and later custody remain uncertain.** A mistaken entrance is a useful first lead because the visible shelf differs from the expected one. Confidence is low.

### Evidence and chronology

- **E1** The receipt says “12 Bay Court, East lobby.” This records the requested location.
- **E2** At 14:06 the carrier sent a photo of the parcel on a blue shelf beside a tile marked “12.” No entrance name is visible. The app and email use the same photo.
- **E3** The resident reports finding the East lobby’s white shelf empty at 14:20. The resident last saw a blue shelf in the West lobby a month ago.
- **E4** No collection alert arrived. The resident says alerts are sent only for locker pickups.

### Overlooked clue

The number on the tile does not distinguish entrances. The shelf color might, provided it was still distinctive that day. A missing locker alert tells us little about an open shelf. The sending time gives no exact placement time.

### Competing explanations

| Account | What fits | What limits it | Useful prediction |
|---|---|---|---|
| Wrong lobby | E2 and E3 differ in shelf color. | The remembered layout may have changed. | A fixed feature beside the West shelf matches E2. |
| Correct lobby, later move | E3 describes a later visit. | No move is documented and the color differs. | The photographed position existed in East and a subsequent transfer may be recorded. |
| Wrong delivery image | E2 shows a common building number. | No contradictory parcel identifier has appeared. | The carrier’s image reference belongs to a different delivery. |

### Reconstruction and limits

The carrier associated a shelf image with the delivery. The parcel was absent from the expected shelf at inspection. No observation establishes who handled it afterward. A theft allegation would exceed the evidence.

### Next steps

1. Ask the building desk to compare the fixed tile and shelf surroundings with both current lobbies and check ordinary intake records. A unique West match prioritizes that location. An East match shifts attention to transfers. A match to neither calls for verification with the carrier.
2. Confirm recovery using the parcel identifier. Keep names, full labels and images of bystanders private. If it remains missing, give the carrier the tracking reference through its normal support channel.

**New evidence.** The desk identifies the tile as East and supplies a 14:11 intake entry matching the tracking reference.

**Revision.** Withdraw the wrong-lobby lead. A move into desk custody is now supported. Verify the handoff or pickup record before declaring recovery.

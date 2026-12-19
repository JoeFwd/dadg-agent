---
name: dadg-wreckage-banner-race-crash-2026-12
description: Save load crashed with an NRE in BannerPersistentTextureCache.OnCreateTexture from a vanilla wreckage-flag thread race (21 wreckages); lock patch added 2026-12-15, not yet live-verified
type: incident
topic: incidents-crashes
tags: [save-load, banner, battle-wreckage, threading, harmony]
sources: [Rider pause on the user's save 2026-12-15]
updated: 2026-12-15
---

# Save load crash from the wreckage banner race

Loading a DADG save under Rider paused on a `NullReferenceException` in vanilla
`BannerPersistentTextureCache.OnCreateTexture`, on a native pool thread under
`BattleWreckagesVisualManager.OnTick`. The campaign had 21 battle wreckages, more than the 16 that one
parallel chunk holds. The cause is vanilla; see [[wreckage-parallel-tick-thumbnail-cache-race]].

`GetTableauTextureLarge_Patch1` in the stack is only DADG's `KeepBannerMeshAliveUntilTextureReadyPatch`
wrapper, which returns at once for wreckage callbacks. It was not the cause.

Fix: `DellarteDellaGuerra.Infrastructure/Heraldry/Patches/SerializeThumbnailTextureCreationPatch.cs`,
registered in `DadgServiceContainer`, serializes `ThumbnailCacheManager.CreateTexture`. It compiles and is
uncommitted. It is not yet verified by reloading the same save.

Related: [[wreckage-parallel-tick-thumbnail-cache-race]]

# Annotation Status — Artemis Cowpea

## Published annotation sets (v1.0.0)

The following annotation sets are part of the official v1.0.0 release and are
documented in [`docs/artemis.md`](../../../docs/artemis.md):

| Set | Modality | Annotated images | Instances |
|---|---|---:|---:|
| `standard/instance_segmentation/` | Instance segmentation | — | — |
| `standard/object_detection/` | Object detection | — | — |

See [`docs/artemis.md`](../../../docs/artemis.md) for the full per-set
inventory including image and instance counts.

## Retired annotation sets (not part of v1.0.0)

### `plant_stand_object_detection`

The cowpea `plant_stand_object_detection` annotation set was collected during
the pre-release period but was **retired from published documentation** in
v1.0.0 because annotation coverage was incomplete and the set did not pass
the quality-control threshold applied to the published inventory.

The underlying annotation files may still be present in the S3 bucket at:

```
s3://alliance-artemis-imagesafari/Artemis/cowpea/annotations/plant_stand_object_detection/
```

**This path is not part of the v1.0.0 release.** The annotations are provided
as-is for reference only. They should not be used for benchmarking or
evaluation without independent quality verification. Counts and coverage are
not documented and are not guaranteed to be stable across bucket updates.

If you have questions about this annotation set, open an issue at
<https://github.com/CIAT-Artemis/imagesafari-artemis-crop-images/issues>.

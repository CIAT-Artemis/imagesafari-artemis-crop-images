# Annotation Status — Artemis Sorghum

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

A duplicate sorghum `plant_stand_object_detection` annotation set was present
in the bucket during the pre-release period but was **retired from published
documentation** in v1.0.0. It was identified as a duplicate of an existing set
and excluded from the final annotation inventory.

The underlying annotation files may still be present in the S3 bucket at:

```
s3://alliance-artemis-imagesafari/Artemis/sorghum/annotations/plant_stand_object_detection/
```

**This path is not part of the v1.0.0 release.** Do not use it for
benchmarking or evaluation. If you have questions, open an issue at
<https://github.com/CIAT-Artemis/imagesafari-artemis-crop-images/issues>.

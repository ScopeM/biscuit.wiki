
This is a blueprint with minimal instructions for users that would like to integrate within BISCUIT a model from the [BioImage Model Zoo](https://bioimage.io/#/models).

All BioImage Model Zoo integration is handled in:
`midap/segmentation/bmz_segmentator_jupyter.py`

The key class is:
```python
class BMZSegmentationJupyter(base_segmentator.SegmentationPredictor):
    ...
```

## 1. Add the model entry to `BMZSegmentationJupyter`

Open:
`midap/segmentation/bmz_segmentator_jupyter.py`

Add a new line in the dictionary _MODEL_REF_ that maps BISCUIT names → BioImage.IO slugs:

```python
MODEL_REF = {
    "BioImage.IO_conscientious_seashell": "conscientious-seashell",
    "BioImage.IO_jolly_duck": "jolly-duck",
    "BioImage.IO_idealistic_water_buffalo": "idealistic-water-buffalo",
    # ---- Add your model here ----
    "BioImage.IO_MYMODEL": "my-model-slug"
}
```
+ **Left side**: any internal BISCUIT-friendly name

+ **Right side**: the BioImage.IO slug (model ID on bioimage.io)


## 2. Add the model to the list of default models.
Still in the same file, extend the list:

```python
 DEFAULT_MODELS = ["BioImage.IO_conscientious_seashell",
                   "BioImage.IO_jolly_duck",
                   "BioImage.IO_idealistic_water_buffalo",
                   # ---- Add your model here ----
                   "BioImage.IO_MYMODEL"]
```


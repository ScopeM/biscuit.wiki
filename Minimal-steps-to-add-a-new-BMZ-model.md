
This is a blueprint with minimal instructions for users that would like to integrate within BISCUIT a model from the [BioImage Model Zoo](https://bioimage.io/#/models).

All BioImage Model Zoo integration is handled in:
`midap/segmentation/bmz_segmentator_jupyter.py`

The key class is:
```
class BMZSegmentationJupyter(base_segmentator.SegmentationPredictor):
    ...
```



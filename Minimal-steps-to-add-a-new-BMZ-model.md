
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

## 3. Handling input and output for newly-added BMZ Models

BioImage Model Zoo models differ in how they expect input arrays and how they return outputs. BISCUIT already hides most of the boilerplate, but developers adding a new model should verify the following:

### 3.1 Check model input shape
Some models expect:
+ H × W images
+ H × W × C (multi-channel)
+ a batch dimension
+ ...


Inspect the model’s statements in the BioImage.IO RDF (available within the bioimage page of each model) or via:

```python
from bioimageio.core import load_model
rdf = load_model("my-model-slug") #<--- replace with BMZ name (slug) of chosen model
print(rdf.inputs)
```

Adjust pre-processing in `BMZSegmentationJupyter.run_image_stack_jupyter()` if necessary.

### 3.2 Check model output format
BioImageIO models may output:
+ binary masks
+ instance labels
+ probability maps
+ multi-channel output 
+ ...

Your job is to convert the output into a 2D integer label image for each input, because BISCUIT expects:
seg_bin   → binary mask (0/1)
seg_label → integer instance labels

If the model returns something different (e.g., probability maps), add a simple post-processing step such as:

```python
labels = (prob > threshold).astype(int)
```

or watershed/connected components if needed.

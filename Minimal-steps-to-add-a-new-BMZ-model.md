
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

    # ---- NEW MODEL ----
    "BioImage.IO_MYMODEL": "my-model-slug" <-- BioImageIO ID
}
```
+ **Left side**: any internal BISCUIT-friendly name

+ **Right side**: the BioImage.IO slug (i.e., model ID on bioimage.io; lowercase, hyphenated)


## 2. Add the model to the list of default models.
Still in the same file, extend the list:

```python
 DEFAULT_MODELS = ["BioImage.IO_conscientious_seashell",
                   "BioImage.IO_jolly_duck",
                   "BioImage.IO_idealistic_water_buffalo",

                   # ---- NEW MODEL ----
                   "BioImage.IO_MYMODEL"]
```

This will make the new model appear in the notebook UI.

## 3. Handling input of newly-added BMZ Models

BioImage Model Zoo models differ in how they expect input arrays and how they return outputs. Developers adding a new model should do the following:

### 3.1 Check model input shape
Some models expect:
+ H × W images
+ H × W × C (multi-channel)
+ channel first or channel last
+ a batch dimension
+ etc


Inspect the model’s statements in the BioImage.IO RDF (available within the bioimage page of each model) or via:

```python
from bioimageio.core import load_model
rdf = load_model("my-model-slug") #<--- replace with BMZ name (slug) of chosen model
print(rdf.inputs)
```

To keep BISCUIT clean and explicit, each BMZ model has its own _prep_* function (included in `midap/segmentation/bmz_segmentator_jupyter.py`)

Look at the existing examples for inspiration:
📄 `_prep_jolly_duck`
📄 `_prep_conscientious_seashell`

And create your own method if needed:

```python
def _prep_my_model(self, img2d):
    """
    Prepare input for BMZ model 'my-model-slug'.
    Follow the same return signature as other _prep_* methods:
        return x_bcyx (or x_cbyx, or....), metadata_dict, info
    """
    # 1. convert img2d -> numpy array
    # 2. normalize / resize / pad as required
    # 3. ensure final shape is what expexted by model

    return x_bcyx, metadata, {"shape": img2d.shape}

```

Use `_prep_jolly_duck()` as the simplest template — many models will work with identical logic.


### 3.2. Add a dispatch entry in `run_image_stack_jupyter`
In the same file, extend the model-selection block:

```python
        for im in imgs:
            im2d = np.asarray(im)
            if bmz_id == "conscientious-seashell":
                x_bcyx, _, info = self._prep_conscientious_seashell(im2d)
            elif bmz_id == "jolly-duck":
                x_bcyx, _, info = self._prep_jolly_duck(im2d)
            elif bmz_id == "idealistic-water-buffalo":
                x_bcyx, _, info = self._prep_jolly_duck(im2d)  #NOTE: buffalo shares same prep as duck   
           
            #---  NEW MODEL ---:
            elif bmz_id == "my-model-slug":
            x_bcyx, _, info = self._prep_my_model(im2d)
                                                                                    
            else:
                raise RuntimeError(f"Unknown hard-wired BMZ id: {bmz_id}")
```


## 4. Convert model output into BISCUIT format

BioImageIO models may output:
+ binary masks
+ instance labels
+ probability maps
+ multi-channel output 
+ ...

BISCUIT expects two outputs:

```php
seg_bin   --> binary mask (0/1)
seg_label --> integer instance labels
```

If the model returns something different (e.g., probability maps), follow the existing pattern in:
📄 _prep* + output block in `run_image_stack_jupyter()`.

Often, a simple post-processing step such as:

```python
labels = (prob > threshold).astype(int)
```

or watershed/connected components might be all that is needed.


## 5. **Summary**
To add a new BMZ model, you  need:

✅  1 line in MODEL_REF

✅  1 line in DEFAULT_MODELS

✅  1 new function _prep_my_model()

✅  1 dispatch entry in `run_image_stack_jupyter()`

✅  correct output → _seg_label_ + _seg_bin_ conversion
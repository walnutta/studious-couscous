# Browser Image Classifier

An experiment with browser-based image recognition using ml5.js and a pretrained MobileNet model. Users can select multiple local images; the page displays each image with its predicted label, confidence, and an alternative prediction.

## Stack

JavaScript, p5.js, ml5.js, MobileNet, HTML, and CSS. Inference uses the pretrained model; this project does not train a custom classifier.

## Run locally

```bash
python3 -m http.server 8000
```

Open http://localhost:8000 and select image files. Internet access is required to load the external libraries and pretrained model.

The main classification logic is in `example.js`. The included example images can be used to explore classification behavior.

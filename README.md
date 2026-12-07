# WiderFace-Evaluation

Python evaluation for the [WIDER FACE](http://shuoyang1213.me/WIDERFACE/) validation set (Easy, Medium and Hard AP).
The ground truth is included in `ground_truth/`.

## Setup

```bash
pip install -r requirements.txt
python setup.py build_ext --inplace
```

## Usage

```bash
python evaluation.py -p ./widerface_txt -g ./ground_truth
```

## Prediction format

One file per val image, e.g. `widerface_txt/0--Parade/0_Parade_marchingband_1_20.txt`, holding the image name,
the number of boxes, then one `x y w h score` line per box (top-left corner and size in pixels, score in [0, 1]):

```text
0_Parade_marchingband_1_20
2
349.91 254.20 25.23 32.15 0.990
564.91 303.46 40.60 51.83 0.988
```

Write coordinates as floats and keep low-score boxes (e.g. score > 0.02): both affect AP.
Images without detections still need a file with `0` boxes.

## References

- Based on [wondervictor/WiderFace-Evaluation](https://github.com/wondervictor/WiderFace-Evaluation) (MIT)
- Box-overlap code from [Fast R-CNN](https://github.com/rbgirshick/fast-rcnn) by Sergey Karayev (MIT)

## License

Licensed under the [MIT License](LICENSE).

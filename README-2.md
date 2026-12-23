# UAV image geolocalization on a satellite map

```text
                                        satellite map
  (+)       (+)              +-------+-------+-------+-------+
     \ ___ /                 |       |       |       |       |
      | o |                  |       |       |       |       |
     /  ^  \                 +-------+-------+-------+-------+
  (+)  / \  (+)              |       |       |#######|       |
      /   \        LoFTR     |       |       |###x###|       |
     /     \    - - - - - >  |       |       |#######|       |
    /_______\     MAGSAC     +-------+-------+-------+-------+
    |  . :  |                |       |       |       |       |
    | :  x .|                |       |       |       |       |
    |_.__:__|                +-------+-------+-------+-------+
   drone image                    x = 32.35125 N, 109.64683 E
```

Task: given a single drone image, find the coordinates of its center on a large satellite image. The drone's own GPS is used only to check the result.

## How it works

1. The satellite image is split into 1507×1004 px tiles with 50% overlap.
2. The drone image is compared with every tile in four rotations: 0°, 90°, 180° and 270°.
3. LoFTR (pretrained outdoor weights, no fine-tuning) finds matching points between the drone image and the tile.
4. USAC_MAGSAC uses these points to estimate a homography and reject false matches. The points that remain are inliers.
5. The tile and rotation with the most inliers win.
6. The image center is projected through the homography onto the tile, then converted to latitude and longitude using the GeoTIFF georeference.

## Why this approach

I chose the tile size on folder 03: I found the location of one drone image by hand in GIS software, overlaid it on the satellite image and looked at how much area it covers.

I first tried SuperPoint + LightGlue. On a few images the results were weak, even when I cut out the correct tile myself: it found almost no matching points. I did not measure this separately, but I assume two reasons: the camera does not look straight down, and the drone image is rotated relative to the satellite image. So I added the four-rotation check and switched to LoFTR.

## Results

Folder 06, 29 images (every 12th of 344).

| Images | Count | MHE | Median | Within 25 m | Within 50 m |
|---|---|---|---|---|---|
| All | 29 | 152.8 m | 24.2 m | 55% | 72% |
| Without 93–184 | 21 | 18.6 m | 16.6 m | 76% | 100% |

MHE (mean haversine error) is the average distance between the predicted and the true coordinates.

### Why the two rows differ so much

For images 93–184 the coordinates in the dataset's csv are unreliable. I computed the distance between consecutive images: at images 93, 99 and 185 it jumps to 1884, 1387 and 377 m, while everywhere else it stays at 166 m or less. For image 97 the recorded point is outside the satellite image. All 8 images with an error above 50 m are in this segment. The same problem is described in the [GeoAnchor](https://github.com/YusufGUNEL/GeoAnchor) project.

## Limitations

- Tested on only 29 images from one flight.
- One image takes about 3 minutes on a T4, because it is compared with all 162 tiles in 4 rotations.
- The tile grid does not reach the right and bottom edges of the satellite image (551 and 242 px are not covered).

## Next step

Reduce the search: before LoFTR, select only the tiles that look similar to the drone image instead of checking all of them. Then compare accuracy and time with and without this selection.

## How to run

1. Open `uav_visloc.ipynb` in Google Colab and select a T4 GPU.
2. Mount Google Drive. Results are saved there after every image, so an interrupted run continues from where it stopped.
3. Run the cells in order. The dataset (17.7 GB) is downloaded automatically.

Dataset: [UAV-VisLoc on Hugging Face](https://huggingface.co/datasets/haiduonghuynhle/UAV_VisLoc_dataset), [paper](https://arxiv.org/abs/2405.11936). The data itself is not included in this repository.

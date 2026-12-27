# UAV image geolocalization on a satellite map

```text
                                        satellite map
  (+)       (+)              +-------+-------+-------+-------+
     \ ___ /                 |       |       |       |       |
      | o |                  |       |       |       |       |
     /  ^  \                 +-------+-------+-------+-------+
  (+)  / \  (+)              |       |       |#######|       |
      /   \       matching   |       |       |###x###|       |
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
3. A pretrained matcher finds matching points between the drone image and the tile. I compared two: LoFTR (outdoor weights) and SuperPoint + LightGlue. No fine-tuning.
4. USAC_MAGSAC uses these points to estimate a homography and reject false matches. The points that remain are inliers.
5. The tile and rotation with the most inliers win.
6. The image center is projected through the homography onto the tile, then converted to latitude and longitude using the GeoTIFF georeference.

## Results

Folder 06, 29 images (every 12th of 344). The main comparison uses 21 of them: for images 93–184 the GPS in the dataset is unreliable (see below).

| Method (21 images) | MHE | Median | Within 25 m | Within 50 m | Time per image (T4) |
|---|---|---|---|---|---|
| LoFTR, 4 rotations | 18.6 m | 16.6 m | 76% | 100% | ~3 min |
| SuperPoint + LightGlue, 4 rotations | 18.3 m | 16.3 m | 76% | 100% | 15.4 s |
| SuperPoint + LightGlue, no rotations | 505.0 m | 33.7 m | 43% | 52% | 3.9 s |

MHE (mean haversine error) is the average distance between the predicted and the true coordinates. SuperPoint + LightGlue also needs 9 seconds once per map to extract the tile features.

The drone flies back and forth, so about half of the images are upside down relative to the map. This is why the version without rotations finds only 11 of 21 images within 50 m.

### Why images 93–184 are excluded

I computed the distance between consecutive GPS points: at images 93, 99 and 185 it jumps to 1884, 1387 and 377 m, while everywhere else it stays at 166 m or less. For image 97 the recorded point is outside the satellite image. On 6 of the 8 test images in this segment two independent methods agree with each other within 2 m, but not with the GPS. The same problem is described in the [GeoAnchor](https://github.com/YusufGUNEL/GeoAnchor) project.

With these 8 images included, MHE is 152.8 m for LoFTR and 263.3 m for SuperPoint + LightGlue.

## How the project went

The work was not linear. It can be roughly divided into two periods: first I was looking for a pipeline that works at all, and later I came back to check my own conclusions.

**First attempt.** My goal was to apply what I had learned in computer vision, so I started with the standard pipeline from my course: SuperPoint + LightGlue. My runtime was limited, so I looked at intermediate results. There were almost no matching points, or they were random, and the selected tiles were wrong.

**Checking one image.** I could not tell what the problem was, so I decided to test the algorithm on a single drone image. I went through the satellite image by hand in GIS software, cut out the area that fits this drone image best and overlaid the two. This is also where the tile size comes from. Then I ran the algorithm on this pair. It found fewer than 10 matches, and they were random.

**Rotation hypothesis.** I went back to the images and noticed what I had missed: the drone image is turned relative to the map. My hypothesis was that this is what breaks the matching, so I added a check in four rotations (0°, 90°, 180°, 270°). At the same time I switched to LoFTR + USAC_MAGSAC. LoFTR has weights trained on outdoor scenes, and I expected them to help, because many tiles are hard to recognize: the nature is monotonous and there are few unique objects.

**A strange error.** The mean error was still 153 m, which meant that something was wrong. I looked at the images with the largest errors and noticed a pattern: the errors depended on the image number. For most images in one series they were almost the same, about 370 m, with one outlier of 1633 m. I assumed that this was a feature of the dataset and not of the algorithm. The GeoAnchor project describes the same problem: the coordinates in this series are shifted by an almost constant distance. I checked it on my own data (see above). These are 8 of my 29 images, almost a third of a small sample, so I did not hide them and report the results both with and without them.

**Second look at SuperPoint + LightGlue.** I returned to my first pipeline and ran it with the four rotations. The first image I ran, `06_0241`, already gave 635 inliers. On the 21 images with reliable GPS the difference between the two methods is within random error, so I cannot say that one is more accurate. My hypothesis about LoFTR was confirmed only partly. The difference appears when I compare the predictions image by image: on 27 of 29 images the methods agree within 12 m, but on `06_0097` and `06_0133` they are about 2 km apart. There the LoFTR prediction fits the neighbouring images, so SuperPoint + LightGlue is most likely wrong. So LoFTR made no large errors here, although it is about 12 times slower.

## Limitations

- Tested on only 29 images from one flight.
- Every image is compared with all 162 tiles in 4 rotations, even though most tiles are clearly wrong.
- The tile grid does not reach the right and bottom edges of the satellite image (551 and 242 px are not covered).

## Next steps

- Check how many inliers SuperPoint + LightGlue has on the two problem images. I expect very few. If so, LoFTR can take over only when there are not enough inliers: fast on most images, reliable on the hard ones.
- Before matching, select only the tiles that look similar to the drone image instead of checking all of them.

## How to run

1. Open `uav_visloc.ipynb` in Google Colab and select a T4 GPU.
2. Mount Google Drive. Results are saved there after every image, so an interrupted run continues from where it stopped.
3. Run the cells in order. The dataset (17.7 GB) is downloaded automatically.

Dataset: [UAV-VisLoc on Hugging Face](https://huggingface.co/datasets/haiduonghuynhle/UAV_VisLoc_dataset), [paper](https://arxiv.org/abs/2405.11936). The data itself is not included in this repository.


# Aerial Wildlife Datasets for Object Detection

This repository contains a collection of wildlife annotated images from aerial view (drones, manned aircraft or satellites). Please create an issue if you want to add a dataset to this list.

**Date** is when the images were taken. Entries marked "Published" give the year of the dataset's paper instead.

## Summary

| Dataset | Animals | Channels | View | Location | Size | Annotations | License |
|---|---|---|---|---|---|---|---|
| [U. Sherbrooke Red Deer](#u-sherbrooke-red-deer-dataset) | Red deer | RGB | Birdview | Canada | 4,071 images | COCO JSON | CC BY-NC 4.0 |
| [WAID](#waid-wildlife-aerial-images-from-drone) | 6 species, incl. livestock and seals | RGB | Birdview & oblique | Various | 14,375 images | YOLO | Not stated |
| [Liège African Mammals](#liege-university-of-african-mammals-dataset) | 6 African mammals | RGB | Birdview | DRC, Botswana, Namibia, South Africa | 1,297 images | CSV | Not stated |
| [AWIR](#awir-aerial-wildlife-image-repository) | Cow, horse, white-tailed deer | RGB & thermal | Birdview | USA | 164 images | YOLO | Not stated |
| [WildlifeMapper](#wildlifemapper-dataset) | 20 species | RGB | Birdview | Kenya | 11,151 images | XML, KML or GeoJSON | Not stated |
| [Wageningen](#wageningen-dataset) | Elephant, giraffe, zebra | RGB | Oblique | Kenya | 561 images | CSV | CC0 1.0 |
| [AED](#the-aerial-elephant-dataset-aed) | Elephant | RGB | Birdview | South Africa, Botswana, Namibia | 2,101 images | CSV (points) | CC0 1.0 |
| [Kenyan Zebras](#kenyan-zebras-dataset) | Zebra | RGB | Oblique | Kenya | 30,627 images | COCO JSON | Not stated |
| [African ungulate and gelada](#african-ungulate-and-gelada-dataset) | Ungulates, gelada, humans | RGB | Birdview | Ethiopia, Kenya | 1,982 images | COCO JSON | CC0 1.0 |
| [BIRDSAI](#birdsai-benchmarking-ir-dataset-for-surveillance-with-aerial-intelligence) | African animals and humans | Thermal | Oblique | South Africa, Malawi, Zimbabwe | 172 videos | MOT | CDLA-Permissive 1.0 |
| [AnimalDrone](#animaldrone) | 10 species | RGB | Birdview & oblique | China | 54,288 frames | Points (MAT, VOC-style XML) | Not stated |
| [SAVMAP](#savmap) | Large mammals (no species labels) | RGB | Birdview | Namibia | 654 images | Polygons (crowdsourced) | AFL 3.0 |
| [BuckTales](#bucktales) | Blackbuck | RGB | Birdview | India | 12 videos + 320 images | MOT17, COCO, YOLO | CC BY-SA 4.0 |
| [KABR](#kabr-kenyan-animal-behavior-recognition) | Giraffe, plains and Grevy's zebras | RGB | Oblique | Kenya | 10+ hours of video | Behaviour labels (no boxes) | CC0 1.0 |
| [MMLA](#mmla-multi-environment-multi-species-low-altitude-drone-dataset) | Zebras, giraffes, onager, wild dog | RGB | Oblique | Kenya, USA | 155,074 frames | YOLO | CC0 1.0 |

## Table of Contents

- [Summary](#summary)
- [Grassland Animals Datasets](#grassland-animals-datasets)
  - [U. Sherbrooke Red Deer Dataset](#u-sherbrooke-red-deer-dataset)
  - [WAID (Wildlife Aerial Images from Drone)](#waid-wildlife-aerial-images-from-drone)
  - [Liege University of African Mammals Dataset](#liege-university-of-african-mammals-dataset)
  - [AWIR (Aerial Wildlife Image Repository)](#awir-aerial-wildlife-image-repository)
  - [WildlifeMapper Dataset](#wildlifemapper-dataset)
  - [Wageningen Dataset](#wageningen-dataset)
  - [The Aerial Elephant Dataset (AED)](#the-aerial-elephant-dataset-aed)
  - [Kenyan Zebras Dataset](#kenyan-zebras-dataset)
  - [African ungulate and gelada dataset](#african-ungulate-and-gelada-dataset)
  - [BIRDSAI (Benchmarking IR Dataset for Surveillance with Aerial Intelligence)](#birdsai-benchmarking-ir-dataset-for-surveillance-with-aerial-intelligence)
  - [AnimalDrone](#animaldrone)
  - [SAVMAP](#savmap)
  - [BuckTales](#bucktales)
  - [KABR (Kenyan Animal Behavior Recognition)](#kabr-kenyan-animal-behavior-recognition)
  - [MMLA (Multi-Environment, Multi-Species, Low-Altitude Drone Dataset)](#mmla-multi-environment-multi-species-low-altitude-drone-dataset)
- [Other related datasets](#other-related-datasets)
  - [Birds](#birds)
  - [Other animals](#other-animals)

## Grassland Animals Datasets

### U. Sherbrooke Red Deer Dataset

https://doi.org/10.5683/SP3/TELIYD

- **Species**: Red Deer
- **Method**: UAV
- **View**: Birdview
- **Location**: A farm near Lachute, Quebec, Canada
- **Date**: September 2018 (Summer), March 2019 (Winter)
- **Images**: It contains 4,071 images in total
    - 1,531 train images in summer
        - 328 images with red deer (3052 total deer)
    - 512 validation images in summer
        - 67 images with red deer (958 total deer)
    - 1,784 train images in winter
        - 437 images with red deer (4652 total deer)
    - 244 validation images in winter
        - 86 images with red deer (675 total deer)
- **Channels**: RGB
- **Annotation format**: COCO JSON
- **License**: CC BY-NC 4.0

<p float="center">
  <img src="imgs/usherbrooke/S_wds_train_23.JPG" width="49%" />
  <img src="imgs/usherbrooke/W_wds_train_1111.JPG" width="49%" /> 
</p>


**Paper**: Moreni, M., Theau, J., & Foucher, S. (2023). Do you get what you see? Insights of using mAP to select architectures of pretrained neural networks for automated aerial animal detection. Plos one, 18(4), e0284449. https://doi.org/10.1371/journal.pone.0284449

### WAID (Wildlife Aerial Images from Drone)

https://github.com/xiaohuicui/WAID

- **Species**: Zebra, Cattle, Camelus, Kiang, Sheep, Seal
- **Method**: UAV & Webscraping
- **View**: Birdview & Oblique
- **Location**: Various
- **Date**: Various
- **Images**: It contains 14,375 images in total
    - 11,118 train images
        - 3,602 images with sheep
        - 3,301 images with cattle
        - 2,709 images with seal
        - 512 images with camelus
        - 443 images with zebra
        - 551 images with kiang
    - 2,054 validation images
        - 349 images with sheep
        - 943 images with cattle
        - 330 images with seal
        - 149 images with camelus
        - 126 images with zebra
        - 157 images with kiang
    - 1,203 test images
        - 173 images with sheep
        - 471 images with cattle
        - 329 images with seal
        - 82 images with camelus
        - 65 images with zebra
        - 74 images with kiang
- **Channels**: RGB
- **Annotation format**: YOLO
- **License**: Not stated (the repository has no license)

<p float="center">
  <img src="imgs/waid/00230018-a254-4dd4-92ed-3d7af03a4097_jpg.rf.99c3a40f59cf7519d3c3c4bc8cc593ae.jpg" width="32%" />
  <img src="imgs/waid/DJI_0039_MOV-231_jpg.rf.72953be5f93307148c82a11ec73d60bb.jpg" width="32%" />
  <img src="imgs/waid/a13frame00000756.jpg" width="32%" />
</p>

**Paper**: Mou, C., Liu, T., Zhu, C., & Cui, X. (2023). WAID: A Large-Scale Dataset for Wildlife Detection with Drones. Applied Sciences, 13(18), 10397. https://doi.org/10.3390/app131810397

### Liege University of African Mammals Dataset

https://dataverse.uliege.be/file.xhtml?fileId=11098&version=1.0

- **Species**: Buffalo, elephant, Kob, Topi, Warthog, Waterbuck
- **Method**: UAV (Virunga images) and manned light aircraft (AED images)
- **View**: Birdview
- **Location**: DRC, Botswana, Namibia, South Africa
- **Date**: 2014-2018
- **Images**: It contains 1,297 images (897 from Virunga, DRC, and 400 from the [Aerial Elephant Dataset](#the-aerial-elephant-dataset-aed)) with 10,239 annotated animals, split by animal as follows
    - 6,962 train animals
        - 1,058 buffalos
        - 2,012 elephants
        - 1,732 kobs
        - 1,678 topis
        - 316 warthogs
        - 166 waterbucks
    - 978 validation animals
        - 102 buffalos
        - 264 elephants
        - 161 kobs
        - 369 topis
        - 43 warthogs
        - 39 waterbucks
    - 2,299 test animals
        - 349 buffalos
        - 688 elephants
        - 477 kobs
        - 675 topis
        - 74 warthogs
        - 36 waterbucks
- **Channels**: RGB
- **Annotation format**: CSV
- **License**: Not stated

<p float="center">
    <img src="imgs/uliege/0af7b1ea3a107e511353adbaba10c2e55a0bddf2.JPG" width="32%" />
    <img src="imgs/uliege/L_07_05_16_DSC00151.JPG" width="32%" />
    <img src="imgs/uliege/S_08_05_16_DSC00659.JPG" width="32%" />
</p>

**Paper**: Delplanque, A., Foucher, S., Lejeune, P., Linchant, J., & Théau, J. (2022). Multispecies detection and identification of African mammals in aerial imagery using convolutional neural networks. Remote Sensing in Ecology and Conservation, 8(2), 166-179. https://zslpublications.onlinelibrary.wiley.com/doi/pdfdirect/10.1002/rse2.234

### AWIR (Aerial Wildlife Image Repository)

https://scholarsjunction.msstate.edu/gri-publications/2/

The paper reports more images than are publicly available. The following specifications are based on the available images, which are specified in this paper: https://www.nature.com/articles/s41598-023-37295-7.pdf

- **Species**: Cow, Horse, White-tailed deer
- **Method**: UAV
- **View**: Birdview
- **Location**: Mississippi, USA
- **Date**: 2021 & 2022
- **Images**: It contains 164 images in total
    - 117 train images
        - 51 images with cow (218 total cows)
        - 38 images with deer (61 total deer)
        - 28 images with horse (88 total horses)
    - 14 validation images
        - 4 images with cow (16 total cows)
        - 5 images with deer (5 total deer)
        - 5 images with horse (18 total horses)
    - 33 test images
        - 13 images with cow (31 total cows)
        - 10 images with deer (11 total deer)
        - 10 images with horse (30 total horses)
- **Channels**: RGB & Thermal
- **Annotation format**: YOLO
- **License**: Not stated

<p float="center">
  <img src="imgs/awir/CA_DJI_0484.jpg" width="24%" />
  <img src="imgs/awir/CA_DJI_0483_R.JPG" width="24%" />
  <img src="imgs/awir/020221_deer_pens_xt2_DJI_0048.JPG" width="24%" />
  <img src="imgs/awir/020221_deer_pens_xt2_DJI_0047_R.JPG" width="24%" />
</p>

**Paper**: Sathishkumar Samiappan, B. Santhana Krishnan, Damion Dehart, Landon R Jones, Jared A Elmore, Kristine O Evans, Raymond B Iglay, Aerial Wildlife Image Repository for animal monitoring with drones in the age of artificial intelligence, Database, Volume 2024, 2024, baae070, https://doi.org/10.1093/database/baae070

### WildlifeMapper Dataset

https://github.com/UCSB-VRL/WildlifeMapper

- **Species**: cattle, white-bearded wildebeest, topi, shoats, kongoni, waterbuck, impala, Grant’s gazelle, Thomson’s gazelle, Cape buffalo, zebra, ostrich, Masai giraffe, warthog, eland, donkey, hyena, hippopotamus, lion, and elephant
- **Method**: UAV
- **View**: Birdview
- **Location**: Masai Mara, Kenya
- **Date**: Published 2024
- **Images**: It contains 11,151 images in total
- **Channels**: RGB
- **Annotation format**: XML, KML or GeoJSON
- **License**: Not stated for the data (the code is MIT)

<p float="center">
    <img src="imgs/wildlifemapper/image668.jpg" width="49%" />
    <img src="imgs/wildlifemapper/image1793.jpg" width="49%" />
</p>

**Paper**: Kumar, S., Zhang, B., Gudavalli, C., Levenson, C., Hughey, L., Stabach, J. A., ... & Manjunath, B. S. (2024). WildlifeMapper: Aerial Image Analysis for Multi-Species Detection and Identification. In Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (pp. 12594-12604). http://openaccess.thecvf.com/content/CVPR2024/papers/Kumar_WildlifeMapper_Aerial_Image_Analysis_for_Multi-Species_Detection_and_Identification_CVPR_2024_paper.pdf

### Wageningen Dataset

https://data.4tu.nl/articles/dataset/Improving_the_precision_and_accuracy_of_animal_population_estimates_with_aerial_image_object_detection/12713903/1

- **Species**: Elephant, giraffe, zebra
- **Method**: UAV
- **View**: Oblique
- **Location**: Kenya
- **Date**: 2019
- **Images**: It contains 561 images in total
    - 393 train images
        - 2,640 elephants
        - 2,160 giraffes
        - 4,182 zebras
    - 56 validation images
        - 140 elephants
        - 93 giraffes
        - 219 zebras
    - 112 test images
        - 288 elephants
        - 261 giraffes
        - 301 zebras
- **Channels**: RGB
- **Annotation format**: CSV
- **License**: CC0 1.0

<p float="center">
    <img src="imgs/wageningen/DPP_00398.JPG" width="32%" />
    <img src="imgs/wageningen/IMG_3386.JPG" width="32%" />
    <img src="imgs/wageningen/IMG_4438.JPG" width="32%" />
</p>

**Paper**: Eikelboom, J. A., Wind, J., Van de Ven, E., Kenana, L. M., Schroder, B., De Knegt, H. J., ... & Prins, H. H. (2019). Improving the precision and accuracy of animal population estimates with aerial image object detection. Methods in Ecology and Evolution, 10(11), 1875-1887. https://besjournals.onlinelibrary.wiley.com/doi/pdfdirect/10.1111/2041-210X.13277


### The Aerial Elephant Dataset (AED)

https://zenodo.org/records/3234780

- **Species**: Elephant
- **Method**: Manned light aircraft, about 3,000-4,000 ft above ground
- **View**: Birdview (cameras up to 35° from nadir)
- **Location**: South Africa, Botswana, Namibia
- **Date**: 2014 to 2018
- **Images**: The paper reports 2,101 images in total, split as below. The Zenodo page gives 2,074 images with 15,581 elephants.
    - 1,649 train images
        - 12,455 elephants
    - 452 test images
        - 3,056 elephants
- **Channels**: RGB
- **Annotation format**: CSV (points)
- **License**: CC0 1.0

<p float="center">
    <img src="imgs/aed/4f4bfaab010674f6f1046db9e20151ebd96e73c7.jpg" width="49%" />
    <img src="imgs/aed/4f10bee7ce6eee15ea2f0cc679c3424d1b9beb92.jpg" width="49%" />
</p>

**Paper**: Naude, J., & Joubert, D. (2019). The aerial elephant dataset: A new public benchmark for aerial object detection. In Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (pp. 48-55). https://openaccess.thecvf.com/content_CVPRW_2019/papers/DOAI/Naude_The_Aerial_Elephant_Dataset_A_New_Public_Benchmark_for_Aerial_CVPRW_2019_paper.pdf

### Kenyan Zebras Dataset

https://keeper.mpdl.mpg.de/d/a9822e000aff4b5391e1/

- **Species**: Zebra
- **Method**: UAV
- **View**: Oblique
- **Location**: Kenya
- **Date**: 2022
- **Images**: It contains 30,627 images in total
    - 162,799 zebras (258 unique zebras)
- **Channels**: RGB
- **Annotation format**: COCO JSON
- **License**: Not stated

<p float="center">
    <img src="imgs/kenyanzebras/000003.jpg" width="32%" />
    <img src="imgs/kenyanzebras/000219.jpg" width="32%" />
    <img src="imgs/kenyanzebras/013215.jpg" width="32%" />
</p>

**Paper**: Price, E., Khandelwal, P. C., Rubenstein, D. I., & Ahmad, A. (2023). A framework for fast, large-scale, semi-automatic inference of animal behavior from monocular videos. bioRxiv, 2023-07. https://www.biorxiv.org/content/biorxiv/early/2023/08/02/2023.07.31.551177.full.pdf


### African ungulate and gelada dataset

https://edmond.mpdl.mpg.de/dataset.xhtml?persistentId=doi:10.17617/3.EMRZGH

- **Species**: zebra, gazelle, waterbuck, buffalo, other, gelada, human
- **Method**: UAV
- **View**: Birdview
- **Location**: Ethiopia and Kenya
- **Date**: 2017-2020
- **Images**: It contains 1,982 images in total
- **Channels**: RGB
- **Annotation format**: COCO JSON
- **License**: CC0 1.0

<p float="center">
    <img src="imgs/africanungulate/DJI_0002 (2).mp4_frame_3354.jpg" width="49%" />
    <img src="imgs/africanungulate/NOV02_2017_DJI_0032-30.jpg" width="49%" />
</p>

**Paper**: Koger, B., Deshpande, A., Kerby, J. T., Graving, J. M., Costelloe, B. R., & Couzin, I. D. (2023). Quantifying the movement, behaviour and environmental context of group‐living animals using drones and computer vision. Journal of Animal Ecology, 92(7), 1357-1371. https://besjournals.onlinelibrary.wiley.com/doi/pdfdirect/10.1111/1365-2656.13904

### BIRDSAI (Benchmarking IR Dataset for Surveillance with Aerial Intelligence)

https://sites.google.com/view/elizabethbondi/dataset

- **Species**: Human, elephant, lion, giraffe, dog, crocodile, hippo, zebra, rhino, unknown
- **Method**: UAV
- **View**: Oblique
- **Location**: South Africa, Malawi and Zimbabwe
- **Date**: Published 2020
- **Images**: It contains 48 real-world videos (1300 frames on average) and 124 synthetic videos (800 frames on average)
- **Channels**: Thermal
- **Annotation format**: MOT
- **License**: CDLA-Permissive 1.0

<p float="center">
    <img src="imgs/birdsai/0000000359_0000000000_0000000064.jpg" width="49%" />
    <img src="imgs/birdsai/0000000367_0000000000_0000002350.jpg" width="49%" />
</p>

**Paper**: Bondi, E., Jain, R., Aggrawal, P., Anand, S., Hannaford, R., Kapoor, A., ... & Tambe, M. (2020). BIRDSAI: A dataset for detection and tracking in aerial thermal infrared videos. In Proceedings of the IEEE/CVF Winter conference on applications of computer vision (pp. 1747-1756). http://openaccess.thecvf.com/content_WACV_2020/papers/Bondi_BIRDSAI_A_Dataset_for_Detection_and_Tracking_in_Aerial_Thermal_WACV_2020_paper.pdf

### AnimalDrone

https://github.com/VisDrone/AnimalDrone

Video frames for animal counting, in two parts: Part A was filmed with the authors' own drones and Part B was collected from the internet. Both parts are only available through Baidu Netdisk, which needs a Baidu account. The counts and formats below come from the downloaded annotation files.

- **Species**: Sheep, cow, horse, yak, wolf, antelope, dog, boar, zebra, giraffe (labelled in Part B only)
- **Method**: UAV
- **View**: Birdview and Oblique
- **Location**: China
- **Date**: Published 2021
- **Images**: 54,288 frames with 3,569,426 point annotations (the paper reports 53,644 frames and 4,049,168 annotations)
  - Part A: 14,754 training and 4,830 test frames (1536×810), with 2,080,363 points
  - Part B: 34,704 frames from 103 clips, with 1,489,063 points
- **Channels**: RGB
- **Annotation format**: Points
  - Part A: one MATLAB `.mat` file per frame, with `result{1}.location` (an N×2 array of pixel coordinates) and `result{1}.number`, and no species
  - Part B: one Pascal VOC-style XML file per frame (exported from the vatic tool), with a species `name` and a `point` per animal. The `size` tags are unreliable: in most files `width` and `height` are swapped
- **License**: Not stated (the repository has no license)

Test frames from Part A (Part B's images, 33 GB, were not downloaded):

<p float="center">
    <img src="imgs/animaldrone/2041.jpg" width="32%" />
    <img src="imgs/animaldrone/3001.jpg" width="32%" />
    <img src="imgs/animaldrone/4201.jpg" width="32%" />
</p>

**Paper**: Zhu, P., Peng, T., Du, D., Yu, H., Zhang, L., & Hu, Q. (2021). Graph regularized flow attention network for video animal counting from drones. IEEE Transactions on Image Processing, 30, 5339-5351. https://isrc.iscas.ac.cn/zhanglibo/pdfs/2021/IEEE_Transactions_on_Image_Processing_2021_02.pdf

### SAVMAP

https://doi.org/10.5281/zenodo.1204408

- **Species**: Large mammals (no species labels)
- **Method**: Fixed-wing UAV
- **View**: Birdview
- **Location**: Kuzikus Wildlife Reserve, Namibia
- **Date**: May 2014
- **Images**: It contains 654 images (4000×3000 px) with 7,474 crowdsourced polygons, several per animal
- **Channels**: RGB
- **Annotation format**: Polygons from a crowdsourcing campaign (ESRI Shapefile and GeoJSON). The dataset page warns that they contain many false positives and should not be used directly as ground truth.
- **License**: Academic Free License 3.0

<p float="center">
    <img src="imgs/savmap/5ec5fc1a21c54c23b30a97f5d52a36f3.JPG" width="49%" />
    <img src="imgs/savmap/26ec1aad6a5248bd9778ff266e6c582e.JPG" width="49%" />
</p>

**Paper**: Rey, N., Volpi, M., Joost, S., & Tuia, D. (2017). Detecting animals in African Savanna with UAVs and the crowds. Remote Sensing of Environment, 200, 341-351. https://doi.org/10.1016/j.rse.2017.08.026

### BuckTales

https://doi.org/10.17617/3.JCZ9WK

- **Species**: Blackbuck
- **Method**: UAV (three flying at once, 80 m above ground)
- **View**: Birdview
- **Location**: Tal Chhapar Wildlife Sanctuary, India
- **Date**: March 2023
- **Images**: Three parts
    - Tracking: 12 videos (5.4K, about 66 s each) with 1.2 million boxes in 680 tracks
    - Re-identification: 730 individuals filmed by two UAVs at the same time
    - Detection: 320 images with 18,488 boxes
- **Channels**: RGB
- **Annotation format**: MOT17 (tracking), COCO and YOLO (detection), custom (re-identification)
- **License**: CC BY-SA 4.0

<p float="center">
    <img src="imgs/bucktales/cllduy3cv0abf078e67v4g3zw.jpg" width="49%" />
    <img src="imgs/bucktales/cllduy3d50aqr078e801nb24s.jpg" width="49%" />
</p>

**Paper**: Naik, H., Yang, J., Das, D., Crofoot, M. C., Rathore, A., & Sridhar, V. H. (2024). BuckTales: A multi-UAV dataset for multi-object tracking and re-identification of wild antelopes. Advances in Neural Information Processing Systems 37 (Datasets and Benchmarks Track). https://arxiv.org/abs/2411.06896

### KABR (Kenyan Animal Behavior Recognition)

https://huggingface.co/datasets/imageomics/KABR

- **Species**: Giraffe, plains zebra, Grevy's zebra
- **Method**: UAV
- **View**: Oblique
- **Location**: Mpala Research Centre, Kenya
- **Date**: January 2023
- **Images**: More than 10 hours of annotated video (5472×3078 px), cut into 400×300 px clips that follow one animal each ("mini-scenes")
- **Channels**: RGB
- **Annotation format**: Behaviour labels per frame in Charades format (7 behaviours plus "occluded"). There are no bounding boxes.
- **License**: CC0 1.0

<p float="center">
    <img src="imgs/kabr/G0067.1_47.jpg" width="32%" />
    <img src="imgs/kabr/ZG0001.1_47.jpg" width="32%" />
    <img src="imgs/kabr/ZP0032.1_70.jpg" width="32%" />
</p>

**Paper**: Kholiavchenko, M., Kline, J., Ramirez, M., Stevens, S., Sheets, A., Babu, R., ... & Stewart, C. (2024). KABR: In-Situ Dataset for Kenyan Animal Behavior Recognition from Drone Videos. In Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision Workshops (pp. 31-40). https://openaccess.thecvf.com/content/WACV2024W/CV4Smalls/papers/Kholiavchenko_KABR_In-Situ_Dataset_for_Kenyan_Animal_Behavior_Recognition_From_Drone_WACVW_2024_paper.pdf

### MMLA (Multi-Environment, Multi-Species, Low-Altitude Drone Dataset)

https://huggingface.co/collections/imageomics/mmla-67f572d3ba17fca922c80182

- **Species**: Plains zebra, Grevy's zebra, reticulated giraffe, Masai giraffe, Persian onager, African wild dog
- **Method**: UAV (DJI and Parrot)
- **View**: Oblique
- **Location**: Mpala Research Centre and Ol Pejeta Conservancy, Kenya; The Wilds, Ohio, USA
- **Date**: January 2023 (Mpala), April-July 2024 (The Wilds), January-February 2025 (Ol Pejeta)
- **Images**: 155,074 frames from 37 videos, with 811K annotations
- **Channels**: RGB
- **Annotation format**: YOLO
- **License**: CC0 1.0

<p float="center">
    <img src="imgs/mmla/mpala_DJI_0206_001498.jpg" width="32%" />
    <img src="imgs/mmla/opc_P0940098_20250311_000350.jpg" width="32%" />
    <img src="imgs/mmla/wilds_P0100010_000058.jpg" width="32%" />
</p>

**Paper**: Kline, J., Stevens, S., Maalouf, G., Rondeau Saint-Jean, C., Nguyen Ngoc, D., Mirmehdi, M., ... & Schultz Lundquist, U. P. (2025). MMLA: Multi-Environment, Multi-Species, Low-Altitude Drone Dataset. arXiv preprint arXiv:2504.07744. https://arxiv.org/abs/2504.07744

## Other related datasets

### Birds

- [Waterfowl Thermal Dataset](https://data.mendeley.com/datasets/46k66mz9sz/4)
- [EpicDuck Challenge Dataset](https://datadryad.org/dataset/doi:10.5061/dryad.rd736)
- [British Antarctic Survey (BAS) Penguin Dataset](https://zenodo.org/records/7702635#.ZChnoHZBxD8)
- [Florida Wading Birds Dataset](https://zenodo.org/records/5033174)
- [Alaskan Waterfowl Dataset](https://doi.org/10.5066/P9UHP1LE)
- [Malvinas Islands Penguin and Albatross Dataset](https://research.repository.duke.edu/concern/datasets/kp78gh20s)
- [Aerial Seabirds West Africa](https://lila.science/datasets/aerial-seabirds-west-africa/)
- [Texas Waterbirds Dataset](https://drive.google.com/file/d/1hoP1ev8Npj5m0MZWZU7LpjU9c8JYYoFe/view?usp=share_link)
- [New Mexico Waterfowl Dataset](https://lila.science/datasets/uas-imagery-of-migratory-waterfowl-at-new-mexico-wildlife-refuges)

### Other animals

- [Costa Rica Sea Turtles Dataset](https://zenodo.org/records/5004596#.ZChnr3ZBxD8)
- [NOAA Sea Lions Dataset](https://www.kaggle.com/c/noaa-fisheries-steller-sea-lion-population-count)
- [NOAA Right Whales Dataset](https://www.kaggle.com/c/noaa-right-whale-recognition)
- [NOAA Arctic Seals Dataset](https://lila.science/datasets/noaa-arctic-seals-2019/)
- [Indian Crocodiles Dataset](https://datadryad.org/stash/landing/show?id=doi%3A10.5061%2Fdryad.s4mw6m98n)
- [Whales from Space](https://doi.org/10.5285/C1AFE32C-493C-4DC7-AF9F-649593B97B2C)

## Contributing

To suggest a dataset, open an issue or a pull request with the same fields used above: species, method, view, location, date, image count, channels, annotation format, license, a sample image and the paper.

A weekly link check runs on GitHub Actions, so broken dataset links show up as a failed run.

## Citation

If this list helps your work, please cite it with the metadata in [`CITATION.cff`](CITATION.cff), or use "Cite this repository" on GitHub.

## License

The text of this list is licensed under [CC BY 4.0](LICENSE). Sample images in `imgs/` belong to the authors of each dataset. They are shown here, resized, for reference under each dataset's own license.

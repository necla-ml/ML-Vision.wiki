Real world applications tend to impose requirements in mixed aspects on object detection:
- person detection in crowded scenes
- long term person tracking from a single and multiple cameras
- densely packed product detection and one-shot learning

## Dataset Curation

It is unlikely one dataset suffices for all purposes but a careful selection and training strategy work better.

General
- [COCO2017](https://cocodataset.org/#home)
- [OpenImages]()


Person Detection
- [WiderPerson](http://www.cbsr.ia.ac.cn/users/sfzhang/WiderPerson)
  * Images/xxxxxx.jpg
  * Annotations/xxxxxx.jpg.txt
  ```
  #dets
  cls x1 y1 x2 y2
  ```
- [CrowdHuman](https://www.crowdhuman.org)

Objects in the Wild
- [SKU110K](https://github.com/eg4000/SKU110K_CVPR19)
  * images/[train | val | test]_xxxx.jpg
  * annotations/annotations_[train | vak | test].csv
  ```
  filename,x1,y1,x2,y2,label,width,height
  val_0.jpg,5,1429,219,1612,object,2336,4160    
  ```
- [Object365](https://www.objects365.org): academic use only






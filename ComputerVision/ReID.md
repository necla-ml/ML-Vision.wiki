## Requirements

- [ ] Single camera tracking improvement
  - [ ] detection misses
  - [ ] feature similarity learning
- [ ] Cross-camera tracking
  - [ ] universal track association
  - [ ] feature similarity learning

## Challenges ##

- cross-modalities
  - lower resolution
  - infrared
  - sketch
  - text descriptions
- long term Re-ID difficulties such as clothes/illumination changes
- group membership Re-ID
- camera angle variations
- person pose variations
- light condition variations
- people wearing similar clothes
- people occluded causing to learn background bias
- people close causing ambiguous identifications


## Datasets ##

- single frame based annotations
  - CHUHK03
  - Market1501
  - DukeMTMC-ReID
  - MSMT17
- sequence of frames based annotations with tracklets
  - LPW
  - MARS
  - LVReID

## Resources

Tutorials
- [10 min introduction](https://www.youtube.com/watch?v=BPNQqHpLSGk&t=259s)
- [New trends of person re-ID system, ACM MM 2020](https://www.youtube.com/watch?v=0qJSqlMvwOk)

References
- [TorchReID](https://github.com/KaiyangZhou/deep-person-reid)
- [Bag of Tricks and A Strong ReID Baseline](https://bit.ly/3rgtDh5)
- [MTA: Multi Camera Track Auto](https://github.com/schuar-iosb/mta-dataset)




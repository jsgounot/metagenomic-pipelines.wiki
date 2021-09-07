**Author** : Jean-Sebastien GOUNOT

### Summary :

Check whether a genome is circular or not.

### Potential tools :

* [Circlator](https://github.com/sanger-pathogens/circlator): A full time assembler
* [Simple-Circularise](https://github.com/Kzra/Simple-Circularise): This one seems way faster
* [Flye](https://github.com/fenderglass/Flye) provides this information after assembly
- [VICA](https://github.com/MrOlm/VICA):  Identifying VIral and Circular content in metAgenomes 

I tried `Simple-Circularise` but output result is not really convincing, not sure how efficient is this tool.

### Potential methods :

Mapping reads using `minimap2` for example (long or short) and detecting multi-mapped reads in both extremity. 
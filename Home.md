# HD-DOT implementation and testing in dogs

As I'm deploying this technique for the first time in dogs (at least in our lab), the first goal of the project consists on comparing an HD-DOT image and a fMRI of my dogs Odin and Kun-kun. The images will be from the same auditory paradigm and will be compared in terms of signal quality, localization consistency and maybe others.

[![Odin and Kun-kun, my dogs and two of my favorite colleagues wearing the cap prototype](https://github.com/rhernandez00/HD-DOT/blob/main/images/OdinAndKunkun.jpg)](https://github.com/rhernandez00/HD-DOT/blob/main/images/OdinAndKunkun.jpg)
*Two of my favorite colleagues wearing the prototype cap for dogs*

The acquisition of an HD-DOT image requires developing a procedures that can be separated in three phases. Pre-acquisition, data acquisition and data processing. This diagram shows the different parts needed to complete the project.

![Diagram showing all the parts needed for the implementation](https://github.com/rhernandez00/HD-DOT/blob/main/images/implementationSteps.png)

The device consists on a cap with tiles that contain the sensors and emitters. Part of the data processing requires the localization of the tiles in a 3D space. Sruthi Srinivasan explained me a solution for this problem which consisted on using stickers with the shape of a triangle and detecting the edges by searching for the color on the stickers. Based on this idea, I developed my own design of a sticker.



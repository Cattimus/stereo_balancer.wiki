## The problem and how this project aims to fix it

Before we jump into the explanation of how this project works, it's necessary to explain some audio concepts. For a typical headphone user, audio will be provided in stereo format. This means that the audio has 2 different <b>channels</b>, one for the left headphone, one for the right headphone. The stereo audio becomes unbalanced when one channel is louder or provides different audio than the other. This is not always in error as many audio projects intentionally unbalance the stereo channels for effect.

### The problem

The problem is not generally this intentional mixing of stereo sound, but rather amateur content providers on platforms like youtube. Audio for one reason or another is unintentionally mixed with unbalanced stereo and leads to the aforementioned problem of having audio come out of only one headphone. Admittedly, this is not a very common problem, and is not a problem at all for users who have speakers instead of headphones.

### The solution

The most simple solution (and the one that was chosen for this project) is to simply mix the stereo channels together into one mono channel, and then copy this channel to both streams. This allows the audio to remain a stereo signal and removes the unbalanced nature without removing any actual data. however, this will destroy the unbalanced stereo effect that is sometimes desired by content providers. Details on the implementation of this are provided [here](https://github.com/Cattimus/stereo_balancer/wiki/How-does-this-project-work%3F).
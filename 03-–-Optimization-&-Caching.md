This section is great for both making the library run faster and understand how it works under-the-hood. **However**, it is not required in order to use the library.

## When To Optimize
There are plenty of times where going through the trouble of optimizing how you use a library can pay off. For this library, I would recommend going through the effort only if it is possible for your application to work with more than 500 instances of the `main` class at once.

Generally speaking, this library can perform most of the `main` class methods over 10,000 times in a second. However, when it come to schemes and gradients it takes considerably longer. Caching was introduced specifically to help combat this issue, but there are still some cases where even that can't help you.

## Utilizing Under-The-Hood Functionality.
For some situations, it may be better to use some of the underlying classes rather than routing through the `main` class. 

### Conversions
If you are only converting a color between spectrums and don't care about the rest of the features, it is always better to use the `convert` class instead of going through the `main` class. However unlike the `main` class, the `convert` class won't magically handle the in-between conversions for you.

#### Through The `main` Class


## Caching
Bla Bla Bla

<p align="center"><br><a href="https://github.com/ProjectCleverWeb/PHP-Color/wiki/02-%E2%80%93-Error-Handling"><img src="https://img.shields.io/badge/Previous%20Page-02%20%E2%80%93%20Error%20Handling-blue.svg?style=flat-square" alt="Previous Page - Error Handling"></a> &nbsp; &nbsp; <a href="https://github.com/ProjectCleverWeb/PHP-Color/wiki/04-%E2%80%93-Importing-A-Color"><img src="https://img.shields.io/badge/Next%20Page-04%20%E2%80%93%20Importing%20A%20Color-blue.svg?style=flat-square" alt="Next Page - Importing A Color"></a></p>
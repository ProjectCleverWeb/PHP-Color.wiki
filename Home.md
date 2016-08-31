# Welcome To PHP Color

### Excuse our dust&hellip; This wiki is still being developed.

---

This is a PHP 7 (and PHP 5!) library for working with RGB, HSL, HSB/HSV, Hexadecimal, and CMYK colors. Create schemes, modify specific color properties, easily convert between color spaces, and make color suggestions quickly and easily with this stand-alone library.

## Features

* Convert any color between the RGB, HSL, HSB/HSV, Hexadecimal, and CMYK color spectrums.
* Dynamically generate 10 different color scheme algorithms for any color. (That's over 165,000,000 possible schemes)
* Check whether a color appears visually dark or light. (uses [YIQ](https://en.wikipedia.org/wiki/YIQ) weights for better accuracy)
* Easily modify a color's hue, saturation, light, red, green, blue, and alpha (transparency) values.
* Generate CSS values on the fly
* Find the contrast between 2 colors.
* Dynamically generate random colors, including for specific color ranges.
* All errors are recoverable, and errors can be triggered as exceptions (default), using `trigger_error()`, or can be turned off for all instances.

## Table Of Contents

- **[01 &ndash; Getting Started](https://github.com/ProjectCleverWeb/PHP-Color/wiki/01-%E2%80%93-Getting-Started) &ndash;** (Installation &amp; Setup)
- **[02 &ndash; Error Handling](#)**
- **[03 &ndash; Optimization &amp; Caching](#)**
- **[04 &ndash; Importing A Color](#)**
- **[05 &ndash; The Alpha Channel](#)**
- **[06 &ndash; Generating A Random Color](#)**
- **[07 &ndash; Getting A Color's Attributes](#)**
- **[08 &ndash; Determining If A Color Is Light Or Dark](#)**
- **[09 &ndash; Convertions](#)** (CSS, Websafe)
- **[10 &ndash; Modify A Color](#)**
- **[11 &ndash; Creating Schemes](#)** (Mathematical &amp; YIQ)
- **[12 &ndash; Gradients &amp; Color Ranges](#)** 
- **[13 &ndash; Misc. Features](#)** (Invert, Blend, Regulate Values, YIQ Score)
- **[14 &ndash; Serialization](#)**

<p align="center"><br><a href="https://github.com/ProjectCleverWeb/PHP-Color/wiki/01-%E2%80%93-Getting-Started"><img src="https://img.shields.io/badge/Next%20Page-01%20%E2%80%93%20Getting%20Started-blue.svg?style=flat-square" alt="Next Page - Getting Started"></a></p>
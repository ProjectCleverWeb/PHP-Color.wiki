Importing a color is fairly straight forward, and can be done several ways.

## Importing String &amp; Integer Values
Strings and integers are always assumed to be Hexadecimal values. Strings can be either be 3 or 6 characters long, and can be optionally prefixed with a [octothorpe](http://blog.dictionary.com/octothorpe/) (#). Integers are interpreted as PHP hexadecimals but can be represented as any integer that PHP can interpret.

### Example 
```php
use \projectcleverweb\color\main as color;

// The below all result in the same object
$color = new color('#333333');
$color = new color('#333');
$color = new color('333333');
$color = new color('333');
// NOTE: 0x333333 IS NOT the same as 0x333
$color = new color(0x333333);
$color = new color(3355443);
```

## Importing Array Values

## Handling Import Errors

<p align="center"><br><a href="https://github.com/ProjectCleverWeb/PHP-Color/wiki/03-%E2%80%93-Optimization-&-Caching"><img src="https://img.shields.io/badge/Previous%20Page-03%20%E2%80%93%20Optimization%20&%20Caching-blue.svg?style=flat-square" alt="Previous Page - Optimization & Caching"></a> &nbsp; &nbsp; <a href="https://github.com/ProjectCleverWeb/PHP-Color/wiki/05-%E2%80%93-The-Alpha-Channel"><img src="https://img.shields.io/badge/Next%20Page-05%20%E2%80%93%20The%20Alpha%20Channel-blue.svg?style=flat-square" alt="Next Page - The Alpha Channel"></a></p>

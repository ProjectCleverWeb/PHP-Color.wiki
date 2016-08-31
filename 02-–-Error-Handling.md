Error handling in PHP-Color has 3 modes:
- Exceptions
- Standard Errors
- Disabled

By default, all errors are reported via throwing exceptions.

#### NOTICE: All errors are recoverable. All errors will use some type default behavior, that will allow the application to continue running. (Given you properly catch exceptions)

## Exceptions
Configuring:
```php
\projectcleverweb\color\error::$active         = TRUE;
\projectcleverweb\color\error::$use_exceptions = TRUE;
```

Example:
```php
try {
	// Unusable input (Exception Triggered)
	$test = new color(new stdClass);
} catch (\projectcleverweb\color\exception $e) {
	printf('Color Exeption: "%s"', $e);
}

// This will output '000000' because the default behavior for import errors sets the input to black.
echo $test->hex();
```

## Standard Errors
Configuring:
```php
\projectcleverweb\color\error::$active         = TRUE;
\projectcleverweb\color\error::$use_exceptions = FALSE;
```

Example:
```php
// Warning: The color supplied to projectcleverweb\color\color's constructor was not valid in /example.php on line 2
$test = new color(new stdClass);

// Output: '000000'
echo $test->hex();
```

## Disabling Errors
Configuring:
```php
\projectcleverweb\color\error::$active = FALSE;
```

Example:
```php
// No output or error of any kind, just silently sets the color to black.
$test = new color(new stdClass);

// Output: '000000'
echo $test->hex();
```


<p align="center"><br><a href="https://github.com/ProjectCleverWeb/PHP-Color/wiki/01-%E2%80%93-Getting-Started"><img src="https://img.shields.io/badge/Previous%20Page-01%20%E2%80%93%20Getting%20Started-blue.svg?style=flat-square" alt="Previous Page - Getting Started"></a> &nbsp; &nbsp; <a href="https://github.com/ProjectCleverWeb/PHP-Color/wiki/03-%E2%80%93-Optimization-&amp;-Caching"><img src="https://img.shields.io/badge/Next%20Page-03%20%E2%80%93%20Optimization%20&amp;%20Caching-blue.svg?style=flat-square" alt="Next Page - Optimization &amp; Caching"></a></p>
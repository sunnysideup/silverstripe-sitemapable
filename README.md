# Silverstripe Sitemapable module

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-Sitemapable.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-Sitemapable)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-Sitemapable/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-Sitemapable/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-Sitemapable/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-Sitemapable?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/Sitemapable/version)](https://packagist.org/packages/sunnysideup/Sitemapable)
[![License](https://poser.pugx.org/sunnysideup/Sitemapable/license)](https://packagist.org/packages/sunnysideup/Sitemapable)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/Sitemapable/d/monthly)](https://packagist.org/packages/sunnysideup/Sitemapable)

## TL;DR

Add the following interface to any `DataObject` you want to include in the sitemap.

```php
use Sunnysideup\Sitemapable\Interfaces\SitemapableInterface;

class MyDataObject extends DataObject implements SitemapableInterface
{
    // ...
}
```

And they should be added to your sitemap.xml

The interface requires the DataObject to have a `Link` method and an `AbsoluteLink` method.

### That is it?

Yes, that is it. From there, the `_config.php` file in this module will take care of the rest.

## Requirements

See [composer.json](composer.json) for details

### Suggested Modules

See [composer.json](composer.json) for details

## Installation

```
composer require sunnysideup/Sitemapable
```

### Configuration

In the `_config` folder you will find the `Sitemapable.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `Sitemapable.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects. Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz). For exmaple, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).

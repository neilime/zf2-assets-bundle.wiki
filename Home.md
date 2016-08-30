[![Build Status](https://travis-ci.org/neilime/zf2-assets-bundle.png?branch=master)](https://travis-ci.org/neilime/zf2-assets-bundle)
[![Latest Stable Version](https://poser.pugx.org/neilime/zf2-assets-bundle/v/stable.png)](https://packagist.org/packages/neilime/zf2-assets-bundle)
[![Total Downloads](https://poser.pugx.org/neilime/zf2-assets-bundle/downloads.png)](https://packagist.org/packages/neilime/zf2-assets-bundle)

NOTE : If you want to contribute don't hesitate, I'll review any PR.

<a href='https://pledgie.com/campaigns/26668'><img alt='Click here to lend your support to: ZF2 AssetsBundle and make a donation at pledgie.com !' src='https://pledgie.com/campaigns/26668.png?skin_name=chrome' border='0' ></a>

# Introduction

_AssetsBundle_ is a module for ZF2 allowing asset management (bundling & caching) like Css, Js and Less, dependent on modules, controllers and actions .
This module manages the concept of the "development/production" environment.

In development :
 - Files are not bundled for easier debugging.
 - Less files are compiled when updated or if an "@import" inside is updated

In production :

 - All files are bundled and cached once only if needed.
 - Assets path are encrypted to mask file tree (with the exception of files in the "assets" directory)

# Requirements

Name | Version
-----|--------
[php](https://secure.php.net/) | >=5.3.3
[zendframework/zend-eventmanager](https://github.com/zendframework/zend-eventmanager) | 2.*
[zendframework/zend-http](https://github.com/zendframework/zend-http) | 2.*
[zendframework/zend-mvc](https://github.com/zendframework/zend-mvc) | 2.*
[zendframework/zend-modulemanager](https://github.com/zendframework/zend-modulemanager) | 2.*
[zendframework/zend-config](https://github.com/zendframework/zend-config) | 2.*
[zendframework/zend-console](https://github.com/zendframework/zend-console) | 2.*
[zendframework/zend-view](https://github.com/zendframework/zend-view) | 2.*
[zendframework/zend-serializer](https://github.com/zendframework/zend-serializer) | 2.*
[zendframework/zend-log](https://github.com/zendframework/zend-log) | 2.*
[zendframework/zend-i18n](https://github.com/zendframework/zend-i18n) | 2.*
[oyejorge/less.php](https://github.com/oyejorge/less.php) | 1.*
[mrclay/minify](https://github.com/mrclay/minify) | 2.*@stable
[tedivm/jshrink](https://github.com/tedivm/jshrink) | 1.*@stable

# Pages

1. [Installation](Installation)
2. [Use with Zend Skeleton Application](URL_to_wiki/Use-with-Zend-Skeleton-Application)
3. [Configuration](URL_to_wiki/Configuration)
4. [Custom Js](URL_to_wiki/Custom-Js)
5. [Console tools](URL_to_wiki/Console-tools)
6. [FAQ](URL_to_wiki/FAQ)



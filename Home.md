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

* [Zend Framework 2](https://github.com/zendframework/zf2) (latest master)
* [lessphp](https://github.com/neilime/lessphp) (latest master).
* [Minify](https://github.com/mrclay/minify) (latest master).

# Pages

1. [Installation](Installation)
2. [Use with Zend Skeleton Application](Use-with-Zend-Skeleton-Application)
3. [Configuration](Configuration)
4. [Custom Js](Custom-Js)
5. [Console tools](Console-tools)
6. [FAQ](FAQ)



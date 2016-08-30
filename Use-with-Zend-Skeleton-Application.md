This example shows how to convert [ZF2 Skeleton Application](https://github.com/zendframework/ZendSkeletonApplication) to manage assets via AssetsBundle.

1. After installing skeleton application, install _AssetsBundle_ as explained above.

2. Then just create cache directory into "public/".
  ```bash
  cd to/your/project/public/dir/
  mkdir cache
  ```
3. Edit the application module configuration file `module/Application/config/module.config.php`, adding the configuration fragment below:

	```php
	<?php
	return array(
	    //...
	    'assets_bundle' => array(
	    	'assets' => array(
    			'css' => array('css'),
    			'js' => array(
    				'js/jquery.min.js',
    				'js/bootstrap.min.js'
    			),
    			'media' => array('img','fonts')
	    	)
	    ),
	    //...
	);
	```
4. Edit layout file `module/Application/view/layout/layout.phtml`, removing prepend function for assets:
	```php
	 <?php
	//Remove these lines

	->prependStylesheet($this->basePath() . '/css/bootstrap-responsive.min.css')
	->prependStylesheet($this->basePath() . '/css/style.css')
	->prependStylesheet($this->basePath() . '/css/bootstrap.min.css')

	 ->prependFile($this->basePath() . '/js/bootstrap.min.js')
     ->prependFile($this->basePath() . '/js/jquery.min.js')
     ```
5. Save & Refresh.
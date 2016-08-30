# Main Setup

## By cloning project

1. Install the [lessphp fork](https://github.com/Nodge/lessphp), [Minify](https://github.com/mrclay/minify) by cloning them into `./vendor/`.
2. Clone this project into your `./vendor/` directory.

## With composer

1. Add this project in your composer.json:

    ```json
    "require": {
        "neilime/zf2-assets-bundle": "dev-master"
    }
    ```

2. Now tell composer to download AssetsBundle by running the command:

    ```bash
    $ php composer.phar update
    ```

## Post installation

1. Enabling it in your `application.config.php`file.

    ```php
    <?php
    return array(
        'modules' => array(
            // ...
            'AssetsBundle',
            // ...
        ),
        // ...
    );
    ```
You should note that as the ordering of modules matters, you should declare the 'AssetsBundle' module before your application modules to ensure the default settings don't take priority.

2. Insert css & js files into your layout page

    Into the `<head>` part :
    ```php
    echo $this->headScript();
    ```


    At the bottom of the `<body>` part :
    ```php
    echo $this->inlineScript();
    ```
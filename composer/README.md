# Composer for Modern PHP Applications and Framewokrs

This repository contains Dockerfiles to build a variety of [Composer](https://getcomposer.org/) images for various PHP frameworks.

## PHP Extensions

The images include the following PHP extensions:

- exif
- curl
- bz2
- openssl
- curl
- intl
- iconv
- bcmath
- opcache
- mbstring
- pdo_sqlite
- pdo_mysql
- gd
- xml
- zip
- pcntl
- fileinfo

## Usage

To build the images, run `./build` in this directory.

```bash
$ ./build --help
```

The images will be built and pushed to the Docker Hub registry. 

## Tags 

The images are tagged with the following tags: `latest-php8.5`, `2-php8.5` for achitecture `linux/amd64`, `linux/arm64/v8`.


## License

Copyright © 2026 [Nur Rony](https://github.com/nurrony).

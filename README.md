# php-encryption-tool

A command-line tool for encrypting and decrypting entire folders, written in PHP 8 and compiled into a standalone executable with [PHPacker](https://github.com/phpacker/phpacker).

## Features

- Encrypt and decrypt whole folders with a password
- Authenticated encryption (AES-256-CTR with HMAC-SHA256) and PBKDF2 key derivation
- Chunked streaming, so large files don't have to fit in memory
- Builds to a single binary, no PHP runtime needed to run it

## Getting started

This tool can only be used after you build it. The source isn't meant to be run directly.

### 1. Clone and install dependencies

```bash
git clone https://github.com/Ahmed-Osama2022/php-encryption-tool.git
cd php-encryption-tool
composer install
```

### 2. Build

```bash
php build.php
```

`build.php` bundles the project into a `.phar` archive, then uses PHPacker (`phpacker/phpacker ^0.6.4`) to compile it into a standalone executable.

## Usage

Once the build has finished, use the generated binary on your own folders.

```bash
# Encrypt a folder
./<binary-name> encrypt /path/to/folder

# Decrypt a folder
./<binary-name> decrypt /path/to/encrypted_folder
```

You'll be prompted for the password.

## License

MIT

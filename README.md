# php-encryption-tool

CLI tool for encrypting and decrypting folders.

![GitHub Stars](https://img.shields.io/github/stars/Ahmed-Osama2022/php-encryption-tool?style=social)
![GitHub Forks](https://img.shields.io/github/forks/Ahmed-Osama2022/php-encryption-tool?style=social)
![GitHub Issues](https://img.shields.io/github/issues/Ahmed-Osama2022/php-encryption-tool)
![GitHub License](https://img.shields.io/github/license/Ahmed-Osama2022/php-encryption-tool)

This project is a command-line interface (CLI) tool designed to securely encrypt and decrypt entire folders on your system. It provides a simple and efficient way to protect sensitive data stored in directories. Ideal for users who need to safeguard their files and folders from unauthorized access.

*   Encrypt entire folders with a strong cipher.
*   Decrypt encrypted folders using the correct password.
*   User-friendly command-line interface.
*   Cross-platform compatibility (requires PHP).

## Installation

Clone the repository and navigate to the project directory.

```bash
git clone https://github.com/Ahmed-Osama2022/php-encryption-tool.git
cd php-encryption-tool
```

## Usage

To encrypt a folder:

```bash
php encrypt.php --folder /path/to/your/folder --password your_secret_password
```

To decrypt a folder:

```bash
php decrypt.php --folder /path/to/your/encrypted_folder --password your_secret_password
```

## Configuration

This tool does not require any specific configuration files. All options are passed as command-line arguments.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

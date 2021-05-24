This extension focuses on developer scenarios that are convenient from within VS Code. Therefore, the following scenarios are **not supported**

* Classic Azure Storage Accounts
* Viewing diagnostics and logs tables is not supported.
* Viewing the contents of tables and queues
* Uploading or downloading binary files (except images)
* Uploading or downloading of blobs is limited to text file types, block blobs and up to 4MB in size. Uploading and downloading of files in file shares is not currently supported.

For these scenarios and other advanced features, please use [Microsoft Azure Storage Explorer](https://storageexplorer.com), which is free and available cross-platform for Linux, MacOS and Windows.

Feedback on unsupported or desired features, as well as issues that you find, is always encouraged. Open an [issue](https://github.com/Microsoft/vscode-azurestorage/issues).

### AzCopy on Linux

`libsecret-1-0` is required for AzCopy transfers on Linux and is not installed by default in many distros running in WSL. Not having this package installed is typically the cause of "UnexpectedQuit" errors from the extension.
To install `libsecret-1-0` on Debian based distros, run

```
sudo apt update
sudo apt install libsecret-1-0
```

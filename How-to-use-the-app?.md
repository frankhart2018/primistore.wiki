# Instructions to use the app

## Overview

- Before moving on to the instructions, we need to understand on a high level how the app works. 
- This application encodes your raw passwords using AES and a randomly generated character set (charset) into a binary string (1s and 0s) which is then encoded into a picture [like this](https://github.com/frankhart2018/primistore/wiki/Image-processing-algorithm-for-decryption#the-passcode-image).
- The AES key and the randomly generated charset is saved on the server running the primistore microservices, the image is supposed to be stored by the user in any location they wish to. 

## Using the app

### 1. Generate the AES key and charset

1. From the navbar (or home page) select `Create Password`.
2. This will prompt you to enter a unique identifier for your passcode (e.g. gmail maybe for your GMail password). 
3. On pressing generate password, this will generate a randomized AES key and charset and store it in the server. 

### 2. Generate password image

1. From the navbar (or home page) select `List Passwords`.
2. From the list of passwords, select `Encrypt` on the password you wish to generate an image for.
3. This will prompt you to enter the raw password, on pressing encrypt, it will populate the table displayed below.
4. Next click on `Download Image` and this will download the encrypted password in the form of the image, and store it securely somewhere.

### 3. Fetch the password from the password image

1. From the navbar (or home page) select `List Passwords`.
2. From the list of passwords, select `Decrypt` on the password you wish to fetch.
3. Upload the image (from where you saved it) and press decrypt.
4. This will upload the image, and use the saved keys and charsets in the server to decrypt.

**Note**: The image is deleted from the server as soon as its contents are read for security reasons. 
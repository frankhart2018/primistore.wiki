# Overview

The algorithm has three parts:

1. Convert the image to strictly B/W.
2. Getting row statistics.
3. Decoding row statistics to get 1s and 0s.

## 1. Convert the image to strictly B/W

- Converting the image to a strict black-and-white picture, which basically means each pixel in the resulting image should either be black (0) or white (255). 

- Any pixel value that lies between these values is converted to these using a constant threshold value of 100, any pixel that is less than that is down-rounded to 0, anything greater than equal to that is up-rounded to 255. 
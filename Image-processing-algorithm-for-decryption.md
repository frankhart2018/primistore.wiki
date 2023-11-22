# Overview

## Disclaimer

<details>
    <summary>What is Document360</summary>
    <p>A well structured product to create a world class knowledge base for your customers and employees. Content producers get the power whereas the Content consumers get the simplicity.</p>
<h4>Core parts</h4>
<p>Knowledge base portal</p>
<p>Knowledge base site</p>
<p>Knowledge base widget</p>
<p>API documentation</p>

    </details>

The following images might hurt your eyes a bit. 

## The passcode image
Before beginning, we should see what an encrypted password might look like, this way the algorithm will make more sense:

![sample](https://github.com/frankhart2018/primistore/assets/38374913/c2800367-72e5-4d69-89e2-c4657b1507e7)

## Key Parts

The algorithm has three parts:

1. Convert the image to strictly B/W.
2. Getting row statistics.
3. Decoding row statistics to get 1s and 0s.

## 1. Convert the image to strictly B/W

- Converting the image to a strict black-and-white picture, which basically means each pixel in the resulting image should either be black (0) or white (255). 

- Any pixel value that lies between these values is converted to these using a constant threshold value of 100, any pixel that is less than that is down-rounded to 0, anything greater than equal to that is up-rounded to 255. 

## 2. Getting row statistics

- As the name suggests, it collects some statistics about each row of the image, where a single row is one pixel in height, i.e. a row of pixels. If an image is 24px by 36px then there will be 24 rows that need to be iterated on, in this step.

- Two types of rows are completely ignored, and no statistics are collected for these:
    
    i. A row that is 100% all-white pixels (i.e. a row with only 255s) as this is probably a pixel row that is part of the images margin, and is completely white and cannot possibly contain any useful information.

    ii. A row that is at least 80% black pixels (i.e. a row with at least 80% pixels), these pixel rows make up the horizontal lines separating the boxes in the encrypted image. 
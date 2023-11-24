# Overview

## Disclaimer

The following image might hurt your eyes a bit. Try not to stare for long. 

## The passcode image
Before beginning, we should see what an encrypted password might look like, this way the algorithm will make more sense:

![sample](https://github.com/frankhart2018/primistore/assets/38374913/c2800367-72e5-4d69-89e2-c4657b1507e7)

## Key Parts

This algorithm is used to decode images like the one shown above into 1s and 0s, in a way it retrieves the data from the box with dots memory image. 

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
    
    i. A row that is 100% all-white pixels (i.e. a row with only 255s) as this is probably a pixel row that is part of the image's margin, and is completely white and cannot possibly contain any useful information.

    ii. A row that is at least 80% black pixels (i.e. a row with at least 80% pixels), these pixel rows make up the horizontal lines separating the boxes in the encrypted image and do not have the actual information we need.

- If the row doesn't match either of the above-mentioned criteria, then the first thing we do is add the current row index to a list. Next we check if the difference between this row's index and the previous row's index (from the list of row indices) is 1 or not. If it is not, then that means we skipped some rows, and rows are skipped in either of the two above-mentioned conditions, and since case 1 is just for the margins in the image, the skipping is definitely because of case 2 in between these rows. So we know we encountered a horizontal line, and we can update the current row (that starts at 0) by 1. 

- The final thing required in this part of the algorithm is to actually create the row statistics, this is a dictionary (hash map with key as the current row number (note, this is not equal to the row index, the current row computation is detailed in the previous step). The value of the map is a tuple containing two values:

    i. The current row index (the actual index)

    ii. The number of black pixels (value is 0) in the row

- But an actual row in the image can consist of multiple pixel rows, which one should we select to get the data points (1s and 0s) accurately? The answer is the one with the maximum black count (which in case of an empty row - a row with no data will be pretty much the same for all pixel rows), that's why the map contains the max value till the current pixel row of the black count, and finally for each row (actual row) contains the pixel row index with the maximum black count, as reading the data (1s and 0s) from this row would be easiest.

## 3. Decoding row statistics to get 1s and 0s

- We now have a map with the actual rows and the pixel row indices with maximum black pixel counts in that actual row. In the case of the above image, the map will have 48 key-value pairs, as it is a 48 by 114 table. 

- It is finally time to get the actuals 1s and 0s, the data that was originally encoded in the image. 

- We then go through each of these 48 key-value pairs (48 is just for the above case, it might be different for a different table size), for each row we get the indices (i.e. the column index - starting with 0) of all zero values (pixel value 0). 

- Next, we compute the difference between each of these starting with second and first, till the last value in this index list. We then filter this list out to have values greater than 1 only (that means only the columns indices where there's a transition from 0 to 255 or 255 to 0, because if the 0s were continuous the difference in their indices would be equal to 1. 

- Now that we have the zero indices difference list, we find the max distance between subsequent 0s, the maximum of these index distances will be the distance between the column lines for a single box, we then floor it to the nearest 10s (e.g. 27 floored down to 20) and this will be our threshold (for what? read the next point for finding out). 

- The entire list of zero index differences is now iterated over, and if the difference is less than the threshold, that means there was a dot in between the two vertical lines in the box (and what is a dot? Right it is 1), and since the difference was lesser and the dot was in middle we need to skip over two in this iteration and then add a 1 in our row value list. Why 2? Because the difference will contain the distance between the vertical line to the dot and then from the dot to the vertical line that encloses that box. What happens if the distance is greater than the threshold? Simple, there is no data in the box, a 0 is added to the row value list, and the index of zero index difference list is updated by 1 because that's what you need to skip over to the next box. 

- And iterating over all the rows we get this row value list, which is then appended to a bigger list of all rows and finally, this is converted to a numpy array to get a 2D array of shape (48, 114) (for the example above) with 1s and 0s - we got the data we encoded. 
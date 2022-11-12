## Function Parameteres
For the blur effect, we implemented the next algorithm, this algorithm is stored inside the function **matrixBlurring**. The input parameters are:

* A vector of unsigned char elements. This values are the extracted information from the input BMP image. 

NOTE: The function **matrixBlurring* is called 3 times for each color (red, blue, green), for each call the vector used as a parameter have only the information of its corresponding color.

```c
 for(int i = 0; i < width*height; i++){
      blurredBlue[i] = matrixBlurring(originalBlue, width, height, blurringLevel, i);
      blurredRed[i] = matrixBlurring(originalRed, width, height, blurringLevel, i);
      blurredGreen[i] = matrixBlurring(originalGreen, width, height, blurringLevel, i);
   }
```

* The width and height values of the input images.

* The "blurring level" for the image. This parameter indicates the size of the matrix that we are going to use to make the blur effect. The size of the matrix is indicated with the formula:
**matrixSize = (blurringLevel * 2) + 1**.

So, a level 1 of blurring will create a 3x3 size matrix, a level 2 will create a 5x5 size matrix and so on consecutively.

* Position. This parameter indicates the index of the pixel we want to blur, the index is extracted from the iterator of a for loop which traverses the vector of the bits of each of the 3 colors.

## Algorithm Operation
The blur effect consists of the mean of the adjacent elements of the pixel we want the blur. To determine if all elements ot the matrix are inside of the image we create some variables, this are **pivot**, **row** and **pixel**.

### Pivot explanation

The pivot is a variable that goes through the original image, this tour is done only in the pixels that are directly above or below the pixel we want to blur. 

The number of pivots in a matrix is determine by the same formula as the matrix size.
**#pivots = (blurringLevel * 2) + 1**

The pivots are also used as indicators of the existence of the elements inside the image, if the pivot position is a valid position (greater than 0 and lower than the maximum position of the image (which is **height * width**)) the elements that are on the same row as the pixel are inside the image.
 
![blur1](https://user-images.githubusercontent.com/100871742/201453883-7d0295db-be3c-4ab7-98d5-5e45dca15bb9.jpeg)
In the image shown above, there are 5 pivots inside the red matrix (the matrix generated to obtain the center's pixel mean).

The position of the pixel we want to blur (center, blue dot) is 30, to obtain the position of all pivots we used the next code:

```c
for (int i = -blurringLevel; i <= blurringLevel; i++){    
      pivot = position + i * width;
```
If the position of each pivot is **greater than 0** (the pivot is not above the top edge of the image) and **lower than (width * height)** (the pivot is not below the bottom edge of the image) it means that the row of the matrix in which the pivot is located is inside the image, this can be seen in the image above. In that case all 5 pivot rows are inside the image.

### Row explanation
This variable is used for cases in which some values ​​of the matrix "leave" the image at the right or left edges but their index is still inside the image.
This case can be seen in the next picture.

![blur2](https://user-images.githubusercontent.com/100871742/201453665-dba2b5cd-09a6-415b-b9d6-db8177d415ca.jpeg)

The desired case is that all the elements that are inside the red square are used (doesn't matter if they're inside or outside the image), if this variable didn't exist, the values ​​that are inside the dotted blue square would be included in the mean which is wrong because they are not adjacent elements of the pixel we want to blur.

### Pixel explanation
This variable is used to identify every element that is in the same row as the pivot. The pixel will travel through the pivot, the number of pixels in a pivot's row is the same as the amount of pivots inside the matrix. 

For the pixel to be considered in the calculation of the mean needs to be in the same row as the pivot, (in the second image a pixel in the same row as the pivot but outside the image shows that the pixel doesn't exist and it must be considered as 0 instead of using a pixel with the next position (this pixel is not adjacent to the center like the pixels located within the dotted blue square)), so we used the variable **row** (explained above) to determine the pixel's row. 

We use the following code for this:

```c
if (pixel >= (row * width) && pixel <= ((row + 1) * width - 1))
```
This line specifies if the pixel is adjacent to the pivot (if the pixel is adjacent to the pivot, is considered adjacent to the center), or the pixel is on a different line than the pivot.

The pixel is also used as a index in vector, so if the pixel is adjacent of the center and is inside the image, it'll be considered to the calculation of the mean, if not, it will be consider as a 0. 

## Function return
The function return the value of the mean of each pixel, the mean is a summation of every pixel that is considered as adjacent to the pixel we want to blur and finally this summation is divided by the total amount of the matrix's elements.

**#matrixElements = ((2 * blurringLevel) +1) ^ 2**

```c
   mean = mean / (pow((2 * blurringLevel + 1),2));

   return mean;
```
This whole process is made for each pixel of the 3 color vector, after the function return the mean of every color the next for cycle place the means in the correct order so the blurred image is created.
```c
//New Image
   j = 0;
   for(int i = 0; i < width*height*3; i += 3){
      arr_blurred[i] = blurredBlue[j];
      arr_blurred[i + 1] = blurredGreen[j];
      arr_blurred[i + 2] = blurredRed[j];
      j++;
   }

   for(int i = 0; i < width*height*3; i++){
      fputc(arr_blurred [i], outputImage);
   } 
```




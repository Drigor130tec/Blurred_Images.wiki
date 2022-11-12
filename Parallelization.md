Parallelization was used on this project to improve the efficiency of the code. The code uses 500 threads, which was the optimal amount when ran on Ubuntu. The parallelization is made with Open MP, and is only used in one section of the code, which is the following:

```cpp
#pragma omp parallel
   {
   #pragma omp for
   for(int i = 0; i < width*height; i++){
      blurredBlue[i] = matrixBlurring(originalBlue, width, height, blurringLevel, i);
      blurredRed[i] = matrixBlurring(originalRed, width, height, blurringLevel, i);
      blurredGreen[i] = matrixBlurring(originalGreen, width, height, blurringLevel, i);
   }
   }
```

The ` #pragma omp for` directive indicates that each iteration of the `for` loop will be handled by a different thread. This was implemented this way because the `matrixBlurring` function was the most time consuming, and each iteration of the for loop uses different data, so there is no data loss when the iterations are ran in parallel. This type of parallelization is called task parallelization.
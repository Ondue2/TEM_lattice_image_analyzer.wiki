This manual provides instructions for each cell of TEM_analyzer. You can run the cells with the provided image (TEM image of Fe3GaTe2 single crystal) and parameters as a tutorial.

### 1. Import modules

![image](https://github.com/user-attachments/assets/e0eb7cc2-a4cd-43c2-9169-1cd542fcafed)

You will need **Python 3**, **numpy**, **matplotlib**, and **tensorflow**. And you will also need whatever module, depending on the file type of your TEM image. Here, the module is "hyperspy" for "*.dm4". The modules "tools", "Gaussian_functions", and "optimization" are internal modules to be used.

### 2. Import TEM images

![image](https://github.com/user-attachments/assets/21212d92-d437-4505-a26a-198dbcde2b31)

This cell is to upload TEM images. TEM images should be in `base_dir`. You may want to use another module to import your TEM images. But the image should eventually be assigned to `TEM_array` as an array.

### 3. Image rotation, crop, normalization, noise threshold

![image](https://github.com/user-attachments/assets/eba8a71a-8a21-4319-a13d-1e3cb243bd15)

This cell is to preprocess the image. You can adjust `rotate_angle` to rotate the TEM image so that the unit cells in your TEM image are well aligned. You can crop the image using `up`, `down`, `left`, and `right`. `low_intensity_threshold` defines the threshold intensity in ratio to the maximum intensity of the image, below which all signals are removed. Setting the threshold helps remove the background signal, so keep the Gaussian function from spreading out. `normalized_maximum_intensity` normalizes the maximum intensity of the image to the value. The cell will output two figures. One shows how the image is rotated and cropped, as follows.

![image](https://github.com/user-attachments/assets/de04ce7a-717d-40c7-b705-c1e6c2f132f2)

The second shows the rotated and cropped image, after applying the threshold, as follows.

![image](https://github.com/user-attachments/assets/1900a925-84e6-4d6b-9067-8aa7da453c52)





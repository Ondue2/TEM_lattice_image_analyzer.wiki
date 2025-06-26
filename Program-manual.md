This manual provides instructions for each cell of `TEM_analyzer`. You can run the cells with the provided image (TEM image of Fe<sub>3</sub>GaTe<sub>2</sub> single crystal) and parameters as a tutorial.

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

### 4. Lattice positions generator and intensity investigator

![image](https://github.com/user-attachments/assets/78589c1e-a285-4b33-9a3f-351f09152c40)

`TEM_analyzer` uses the lattice information you provide as the initial guess parameters for TEM image simulation. This cell inputs the lattice information, and you can check that the lattice information you provide is well matched with the lattice structure of the TEM image. `TEM_analyzer` only provides a rectangular unit cell. `x` and `y` are the lateral and vertical lattice parameters of the unit cell, respectively, in Angstroms. `x_off` and `y_off` are x and y coordinates of the lattice point of the upper left unit cell in pixels. Lattice points are defined as the upper left corner of each unit cell. Note that the x coordinate increases from left to right and the y coordinate increases from top to bottom. `len_pix ` is the length of one pixel in Angstroms. `row` and `col` are the number of rows and columns of the unit cell in the TEM image. `sliding` is for the unexpected displacement of the rows with respec to the first row. 

This cell outputs three features. The first one shows you the TEM image with the unit cell grid drawn based on the inputs you provide, as follows. 

![image](https://github.com/user-attachments/assets/f630a477-cfd4-4980-8312-ba13d2bb4f3b)

You can check if the lattice information well describes the TEM image. The second one shows you each cell of the unit cell grid separately, allowing you to check them more carefully.

![image](https://github.com/user-attachments/assets/faf58437-a32e-4d75-acef-346fac924abe)

The last output utilizes the notebook interactive widget. It shows the average cell of the unit cell grid (left), horizontal intensity scatter (middle), and the vertical intensity scanner (right), with the manipulators on top, as follows.

![image](https://github.com/user-attachments/assets/39197dab-7247-42b0-9908-7fa224968937)

As you tune the horizon and vertical manipulator, the red and blue lines on the left figure move, respectively. The middle and right figures show the intensity profile of the red and blue lines, respectively. You can check the overall intensity of each atom. You will need the information to input the initial guess of atomic intensity. 


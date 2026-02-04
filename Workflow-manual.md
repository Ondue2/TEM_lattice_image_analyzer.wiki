This manual provides instructions for each cell of `TEM_analyzer`. You can run the cells with the provided image (TEM image of Fe<sub>3</sub>GaTe<sub>2</sub> single crystal) and parameters as a tutorial.

### 1. Import modules

<img width="756" height="261" alt="image" src="https://github.com/user-attachments/assets/c3df0abb-dae8-4114-bf9d-37b1d2451a90" />

You will need `Python 3`, `Numpy`, `Matplotlib`, and `TensorFlow` for basic numerical operations, plotting, and optimization. You will also need `ipywidgets` to support some interactive features. `tools_v2` is a package of useful functions, which requires `SciPy` and `scikit-image` to import. `Gaussian_functions_v2` is a package of a TEM image simulator using Gaussian functions. `loss_functions` is a package of functions calculating losses for optimization.

All data will be saved in the directory `base_dir,` and all file names will include _` sample` at the end of the file name before its extension, which helps you identify files.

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

### 5. Atomic positions generator

![image](https://github.com/user-attachments/assets/937e4dc5-c8f8-4cb9-8917-ed8e2ed55096)

Here, you can put atomic coordinates in the unit cell as a dictionary into `Atom_positions_dic`. The unit is the ratio relative to the lattice constant of the unit cell of the TEM image. The output will show the coordinate markers in the unit cell of the TEM image, as follows.

![image](https://github.com/user-attachments/assets/84d0afc1-d16c-4d48-b7fd-2b9147d725fb)

### 6. Positions generator

![image](https://github.com/user-attachments/assets/fcd2a0de-0dd8-4164-8a1d-cd487ed3f436)

The output of this code will generate the position of the parkers in the TEM image based on the lattice information you provided. You can check that the markers are well approximating the real positions. The output will look as follows.

![image](https://github.com/user-attachments/assets/4f36b709-9329-4eec-859b-9f921d75474f)

7. Parameter initialization for lattice optimization

![image](https://github.com/user-attachments/assets/aab50d00-1896-4734-a5af-58862820b4e0)

This code is for the parameter initialization and hyperparameters for lattice optimization. In the following lattice optimization cell, the TEM image will be fitted, and the lattice constant and atomic positions in the unit cell, as well as corresponding Gaussian amplitudes and widths, will be optimized. Here, those parameters will be initialized based on the lattice information that you provided so far. If the optimization went wrong in the following lattice optimization cell, you can come back here to initialize parameters. 

In `TEM_analyzer`, Gaussian fitting is only conducted within certain areas covering the images of atoms, since fitting the entire image is computationally expensive. The hyperparameter `pad_size_list` determines the fitting area for Gaussian fitting. `amplitude_pri` and `width_pri` specify the initial guess of the Gaussian amplitude and width, respectively, for each atom. In the following lattice optimization cell, the lattice constants x and y will be updated by the amount of the steps at each iteration. `x_update_step` and `y_update_step` are the hyperparameters for the steps. The reduced mean square (RMS) error between the simulated TEM image from Gaussian fitting and the given TEM image will be calculated and accumulated in `loss_array`.

### 8. Lattice optimization

![image](https://github.com/user-attachments/assets/32ab8aae-737c-4f6b-abb1-6e6134eca28b)

Lattice optimization cell conducts the fitting of the TEM image and optimizes the lattice parameters. The optimized lattice parameters and the Gaussian function parameters will be saved with the file names assigned to `lattice_atom_positions_file_name` and `params_init_file_name`, respectively. The atomic coordinates for every single atom and corresponding Gaussian function parameters will also be generated for future optimization and will be saved with the file names assigned to `every_positions_init_file_name` and `every_params_init_file_name`, respectively. You can also specify the file name for the loss data with `loss_file_name`.

Lattice optimization will optimize the position information, like lattice constants or atomic coordinates, and the amplitude information, like Gaussian amplitude and width, separately. `num_amp` is the number of iterations for amplitude information in a set. `num_posit` is the number of iterations for position information in a set. For example, if `num_amp` = 2, and `num_posit` = 3, the program conducts the amplitude optimization 2 times and subsequently conducts the position optimization 3 times, compositing to a set. `num_epoch` is the number of sets that will be iterated. For amplitude optimization, the Adam optimizer will be used, and `learning_rate` is the rate for the Adam optimizer. For position optimization, you can choose what kind of position information should be updated. If you want to update the lattice constants and sliding, make `lattices_update` True. If you want to update atomic coordinates in the unit cell, make `positions_update` True. 

The output of this cell will give the track of the loss decrease as shown in the printed forms and graph, as follows.

![image](https://github.com/user-attachments/assets/685ae7ad-895f-4ce7-8ae4-d30a3df17855)

### 8. Lattice optimization results

![image](https://github.com/user-attachments/assets/24dd6256-d4fa-41d6-9283-2f62a768ae03)

This cell will output the results of lattice optimization based on the saved information. Input file names for the saved parameters. First, it will print and save the lattice information as follows.

![image](https://github.com/user-attachments/assets/f712c63d-f1ef-4c07-8e74-0c962d56fcec)

Second, it will output the TEM image with the position markers based on the optimization. 

![image](https://github.com/user-attachments/assets/a01ca740-104d-4f3a-985c-280129edcfda)

Lastly, it will output the TEM image without a marker and the simulated image, which is a result of the optimization, for the comparison.

![image](https://github.com/user-attachments/assets/9b2c41d2-1891-4433-bf21-f2ad8d8db646)

### 8. Lattice optimization unit cell simulation

This cell outputs the comparison between the unit cell drawn by the initial guess and the optimized parameters with position markers. It is useful to showcase the difference or symmetry breaking caught by the optimization process. Here is the example.

![image](https://github.com/user-attachments/assets/4f68a01a-8f67-4d57-b577-40c9247e1b03)

Here, we found the unexpected atomic position shift (the green circles)!

### 9. Parameter initialization for free atom optimization

![image](https://github.com/user-attachments/assets/f2941109-e58e-4345-8be6-7fdaa0bad5de)

In the following cell of free atom optimization, atomic coordinates, Gaussian amplitudes, and widths will be optimized separately. This cell initializes the parameters to the values you got from the lattice optimization. Input the file names for the saved parameters optimized by the lattice optimization.

### 10. Free atom optimization

This cell optimizes atomic coordinates, Gaussian amplitudes, and Gaussian widths separately. The coordinate information will be saved in `positions_file_name`, and the Gaussian amplitude and widths will be saved in `params_file_name`. The hyperparameters `num_epoch`, `num_amp`, and `num_posit` are almost the same as those in lattice optimization. Here, optimized positions are the positions of every single atom instead of the lattice parameters, and the optimized amplitudes are the amplitude and width of every single atom. See also the comments on `gamma` in the notebook.

The output will show the loss history similar to the output of lattice optimization as follows.

![image](https://github.com/user-attachments/assets/b9cddaa3-ba84-4174-9da7-bb2a02590092)

You should see a significant decrease in loss as you move to the free atom optimization from the lattice optimization. Here, there are three losses. One is the current_loss_data, which is the RMS error between the TEM image and the simulated TEM image. Parameter regulation indicates how different the Gaussian amplitude and width are from the values obtained by the lattice optimization, which is scaled by the hyperparameter `reg_params`. Position regulation indicates how different the atomic coordinates are from the values obtained by the lattice optimization, which is scaled by the hyperparameter `reg_posits`. The total loss is the sum of three losses, and the program tries to reduce the total loss. That means, if `reg_params` and `reg_posits` are large, the program tries to keep the atomic coordinates and Gaussian parameters close to the values obtained by the lattice optimization. This helps with the stability of the optimization at the initial iteration. 

### 11. Free atom optimization results

![image](https://github.com/user-attachments/assets/7c264429-2fc9-4ba1-91dd-35d3a56fe6fa)

This cell takes inputs of the file names for the saved parameters and outputs the TEM image with position markers, whose positions have been optimized through the free atom optimization, as well as the given TEM image and simulated TEM image. The output looks like:

![image](https://github.com/user-attachments/assets/c2f5fc5e-7fbd-4d34-9edf-3d573b88deb8)

### 12. Cutting boundary row or col

![image](https://github.com/user-attachments/assets/cf8561a5-1bf6-4d78-8eb0-652e320b747b)

Sometimes, the fitting at image boundaries is not good. You can cut rows or columns. If you input cut_row = _n_, then the uppermost and downmost _n_ rows will be removed symmetrically. If you input cut_col = _n_, then the leftmost and rightmost _n_ columns will be removed symmetrically. This cell will output the same images as the cell `Free atom optimization results`, but with cut images. The following output is with `cut_row` = 1 and `cut_col` = 3.

![image](https://github.com/user-attachments/assets/3121dc32-786f-49da-ab24-4489b9d0c86b)

### 13. Average and standard deviation of Gaussian parameters

![image](https://github.com/user-attachments/assets/48784c68-887e-4dbc-95f1-951cdb9bebfb)

This cell outputs the average Gaussian amplitudes and widths for each atom, along with their standard deviations. You can designate the directory where the output is saved. Here is the example. 

![image](https://github.com/user-attachments/assets/1a9cc900-5cbb-41eb-a78c-0ed821630dcc)

### 14. Average atomic positions and weighted average atomic positions in the unit cell

![image](https://github.com/user-attachments/assets/e4db998a-f48d-4998-9436-046598574075)

This cell outputs average positions for each atom in the unit cell, the weighted average positions, and also the average Gaussian parameters (the same ones as the output of the previous cell `Average and standard deviation of Gaussian parameters`). You can designate the directory where the output is saved. The following is an example of output.

![image](https://github.com/user-attachments/assets/afaa2b6d-50cd-4951-89a8-a2ded12f5b52)

### 15. Average unit cell and weighted average unit cell from free atom optimization

![image](https://github.com/user-attachments/assets/95c43a4a-a418-4cd6-9e57-b8dd2dc42b1d)

This cell outputs the simulated unit cells and the position markers with the average atomic positions and the weighted average atomic positions with the average Gaussian parameters. You can choose the resolution of the image with `resolution`. This is an example of output.

![image](https://github.com/user-attachments/assets/513c8689-4b44-451c-a2c9-cc45eade8ced)




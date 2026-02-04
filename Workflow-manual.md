### 1. Import modules

<img width="756" height="261" alt="image" src="https://github.com/user-attachments/assets/c3df0abb-dae8-4114-bf9d-37b1d2451a90" />

First, you will need to import modules. You will need `Python 3`, `Numpy`, `Matplotlib`, and `TensorFlow` for basic numerical operations, plotting, and optimization. You will also need `ipywidgets` to support some interactive features. `tools_v2` is a package of useful functions, which requires `SciPy` and `scikit-image` to import. `Gaussian_functions_v2` is a package of TEM image simulators using Gaussian functions. `loss_functions` is a package of functions calculating losses for optimization.

All data will be saved in the directory `base_dir,` and all file names will include "_` sample`" at the end of the file name before its extension, which helps you identify files.

### 2. Import TEM images

<img width="753" height="171" alt="image" src="https://github.com/user-attachments/assets/e9a12ab5-b1b1-4f29-9adb-5c1098b8b3c3" />

Then, you will need to import TEM images. `HyperSpy` is a good module supporting .dm4 or .tif files, but you can use other modules. Eventually, you will need to assign a 2d numpy array image (HxW) to `TEM_array`. The imported TEM image will appear as an output.

### 3. Image preprocessing

<img width="849" height="403" alt="image" src="https://github.com/user-attachments/assets/b69c8dcc-5bb6-4933-b3ba-f37f5598ce6c" />

And you might want to preprocess the image to make it easier to handle. You can rotate the image by assigning a finite angle to `rotate_angle`. The image rotation will be conducted using `scipy.ndimage.rotate`. You can also crop the image by setting the parameters of `x`, `y`, `width`, and `height`. The cropped image will be `TEM_array[y:y+height, x:x+width]`. You can also normalize image intensity by setting the maximum image intensity, and you can cut off intensity smaller than some threshold by setting `normalized_maximum_intensity` and `low_intensity_threshold`. The 2d numpy array of the processed image will be assigned to `im_analyzed`, and the tensor of it will be assigned to `tf_im_analyzed`. The processed image will show up for checking. The original image with the red box of cropping boundaries will also appear as a reference.

### 4. Lattice parameter setting and check

<img width="878" height="683" alt="image" src="https://github.com/user-attachments/assets/a3b2b4f6-2806-4bf3-bdcf-027471378336" />

You need to define a lattice to generate the initial optimization parameters. A rectangular unit cell that will fill the image semi-periodically will also be defined based on the lattice parameters. First, you should know the length of a pixel in angstroms, and put the value in `len_pix`. `x_lattice` and `y_lattice` are the lateral and vertical sizes ofthe rectangular unit cell in angstroms, respectively. Lattice information from X-ray diffraction would be useful for determining them.

Then, you need information about how we generate the unit cells filling the images. `x_off` and `y_off` define the x and y coordinates of the upper left vertex of the first unit cell (the top left unit cell) in pixels. Then, unit cells will be repeated to the right, forming the first row, with the column number defined by `col`. Then, a row of unit cells will be repeated downward, and the row number is defined by `row`. Sometimes, especially for van-der-waals materials, you need to put a lateral offset for each row to manifest stacking disorder or sliding. The variable `sliding` defines these lateral offsets for each row except the first, since the offsets are relative to the first row. All generated unit cells will appear as a grid in the TEM image.

To check that the generated unit cells well capture the periodicity of the TEM image, you will look into the intensities of the specified regions of each unit cell. The specified region should capture a landmark, such as the highest-intensity atom. If unit cells well capture the periodicity, intensity should be overlapped. `x_look`, `y_look`, `width_look`, and `height_look` define the x and y coordinates of the upper left vertex and width and height of the specified region, respectively, in pixels. Peak positions of the intensities for each unit cell will also be printed out.

### 5. Unit cell investigator

<img width="384" height="39" alt="image" src="https://github.com/user-attachments/assets/26ceaf10-d27a-44ea-bcf3-c58a831a4e74" />

By running this cell, you can investigate the intensity peak widths and intensities of each atom in the unit cell interactively. 

### 6. Atomic positions in unit cell setting

<img width="838" height="345" alt="image" src="https://github.com/user-attachments/assets/554082ed-4285-445e-be4b-d716953abfc8" />

Here, you will make the dictionary `Atom_positions_dic` by simply putting lists of [x,y] coordinates for each atom in the unit cell. The coordinates will appear as markers on the unit cell image.

### 7. Initialize atomic positions with peak finder unit cell

<img width="781" height="246" alt="image" src="https://github.com/user-attachments/assets/412308b1-a25e-4390-9f49-3f083a0136e1" />

Here, atomic positions in the unit cell you input in the previous cell could be modified using peak finders. For the peak finding, `skimage.feature.peak_local_max` will be used. Peaks will be found in the square neighborhood of the original atomic positions, and the sizes of the neighborhood will be determined by `peak_finder_pad_size_list` for each atom in the unit cell. The edge sizes of each square neighborhood for each atom would be `2*np.array(peak_finder_pad_size_list) + 1` in pixels. If the neighborhood area is too small or the peak is not well defined, the peaks wouldn't be found, and the original atomic positions would be preserved. If you think the peak finder is picking the wrong peak for specific atoms, you can set the elements of `peak_finder_pad_size_list` minimally to 1, so that the peak finder cannot find the peaks, and the original positions are preserved. The modified coordinates will appear as markers on the unit cell image. And you could see whether the peak finder found the peak for each atom or not by the `non counts` printed out.

### 8. Parameter setting for unit cell optimization

<img width="766" height="320" alt="image" src="https://github.com/user-attachments/assets/8ed93bd9-2033-4373-bf97-39dedbace216" />

Here, the pad sizes and initial amplitudes, x width, y width, and theta for ellipsoidal Gaussian functions, are determined for each atom to be optimized. The pad sizes are determined by `pad_size_list` in exactly the same way as `peak_finder_pad_size_list` in the previous cell. The pad sizes should be large enough to cover the tails of the atomic intensities. **Unit cell investigator** could be useful to determine these initial parameters.

### 9. Unit cell optimization

<img width="941" height="729" alt="image" src="https://github.com/user-attachments/assets/604bb8b8-2677-4dc8-bb2c-eb6fcb7306af" />

Here, optimization will be conducted using the gradient descent method. The target is the experimental unit cell image; the optimized unit cell will be simulated, and the MSE between them will be calculated as the loss; then, gradient descent will be used to minimize the loss. You can define the iteration numbers and learning rate in a conventional manner. You can fix some Gaussian parameters for some atoms using `Fixed_params`. `Max_position_modul` defines the maximum possible modulation of the atomic positions by this optimization. If you trust the initialized atomic positions by the peak finder in **Initialize atomic positions with peak finder unit cell** or the ones you manually chose in **Atomic positions in unit cell setting**, you can set this value minimally to 0.5 pixels. If you trust this optimization, you can use a larger value, such as 2 pixels, depending on the TEM image's resolution. The current loss will be printed out regularly, depending on `print_num`, which defines the period of loss printing in the unit of iteration, and the loss evolution graph will also appear after all iterations are done.

### 10. Unit cell optimization result

<img width="942" height="589" alt="image" src="https://github.com/user-attachments/assets/0a780ea6-1ad4-485f-9383-4399021c6f1f" />

This cell will output the optimized simulated unit cell and the experimental unit cell for comparison. The image of the experimental unit cell with the position markers generated by the optimized positions will also be provided. Importantly, by running this cell, you will import saved optimized parameters, so that you can restart optimization at the save point. If you want to initialize parameters, run **Parameter setting for unit cell optimization**. 

The results of atomic positions and Gaussian parameters for each atom will be included in `uc_result_dic`.

### 11. Position generator

<img width="919" height="402" alt="image" src="https://github.com/user-attachments/assets/6ec5942c-c850-4a24-b7dd-a2b198acdd39" />

Based on the optimized unit cell parameters, the atomic coordinates and Gaussian parameters of each atom in the target TEM image will be generated and stored in `positions` and `params`, respectively. The TEM image will appear with the position markers for a sanity check. The loss between the experimental TEM image and the simulated TEM image produced by `positions` and `params` will also show up.

### 12. Lattice correction

<img width="754" height="412" alt="image" src="https://github.com/user-attachments/assets/c90a92f8-f146-42ee-82de-a6ede76e95cc" />

In the case that the TEM image is not perfectly periodic and has some disorder, this cell corrects the lattice points using the peak finder. You should choose the anchor atom, which shows the highest intensity and a clear peak structure by setting `anchor_atom`. The peak finder will search for atomic coordinates in the neighborhood of the previously stored coordinates in `positions`. The size of the square neighborhood will be determined by `anchor_atom_pad` in the same manner as in **Initialize atomic positions with peak finder unit cell**. The corrected lattices will be stored in `lattices_c`, and corrected positions based on `lattices_c` will be stored in `positions_c`. For a sanity check, the TEM image with position markers for the anchor atom and the TEM image with atomic position markers will be displayed. And the loss from these corrected positions will also appear, which is mostly smaller than the loss printed in the previous cell. 

### 13. Position correction with peak finder

<img width="701" height="567" alt="image" src="https://github.com/user-attachments/assets/44ce8cc1-efd4-44c6-84b6-fecc32f0e1a6" />

As the positions in the unit cell were corrected by the peak finder in **Initialize atomic positions with peak finder unit cell**, the same thing will happen, and the corrected positions will be stored in `positions_peak`. If the peak finder couldn't find the peak for some atoms, the previous atomic positions, i.e., `positions_c`, will be preserved. non counts will be printed out for each atom type, so you can check how many atoms the peak finder couldn't find the peaks for. The loss from `positions_peak` will also be printed out. If the peak finder selects many wrong peaks, the loss could increase. In this case, you can deliberately set the pad size in `peak_finder_pad_size_list` smaller so the peak finder couldn't find the peak, and the previous positions are preserved. For a sanity check, the TEM image with the position markers from `positions_peak` will be shown.

### 14. Free atom optimization

<img width="615" height="710" alt="image" src="https://github.com/user-attachments/assets/7ab7ffb6-08f4-47ea-9904-73ca7948fc77" />

A very similar thing happens in this cell to what happens in **Unit cell optimization**, but here, the atomic positions and Gaussian parameters for every single atom in the TEM image will be optimized. 

### 15. Free atom optimization results

<img width="1079" height="615" alt="image" src="https://github.com/user-attachments/assets/c06b384d-f98c-48e8-96b6-967709a0461b" />

This cell will output the optimized simulated TEM image and the experimental TEM image for comparison. The image of the experimental TEM image with the position markers generated by the optimized positions will also be provided. Importantly, by running this cell, you will import saved optimized parameters, so that you can restart optimization at the save point. If you want to initialize parameters, run **Position correction with peak finder**. If you follow the flow to this cell after restarting the kernel, you can skip all the previous cells except the first cell that imports modules, and start from this cell. 

### 14. Average atomic positions and weighted average atomic positions in the unit cell

![image](https://github.com/user-attachments/assets/e4db998a-f48d-4998-9436-046598574075)

This cell outputs average positions for each atom in the unit cell, the weighted average positions, and also the average Gaussian parameters (the same ones as the output of the previous cell `Average and standard deviation of Gaussian parameters`). You can designate the directory where the output is saved. The following is an example of output.

![image](https://github.com/user-attachments/assets/afaa2b6d-50cd-4951-89a8-a2ded12f5b52)

### 15. Average unit cell and weighted average unit cell from free atom optimization

![image](https://github.com/user-attachments/assets/95c43a4a-a418-4cd6-9e57-b8dd2dc42b1d)

This cell outputs the simulated unit cells and the position markers with the average atomic positions and the weighted average atomic positions with the average Gaussian parameters. You can choose the resolution of the image with `resolution`. This is an example of output.

![image](https://github.com/user-attachments/assets/513c8689-4b44-451c-a2c9-cc45eade8ced)




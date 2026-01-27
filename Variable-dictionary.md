`base_dir` (`string`): `TEM_lattice_image_analyzer ` will load data from this directory and save data into this directory. The format should be `f"{actual directory name}/"`.

`sample` (`string`): `TEM_lattice_image_analyzer ` will save all data with the name of `f"data file name_{sample}.ext"`.

`TEM_array` (`np.ndarray`): 2-dimensional numpy array of imported TEM image.

`im_analyzed` (`np.ndarray`): Processed (clipped and rotated) `TEM_array`.

`tf_im_analyzed` (`tf.tensor`): Tensor of processed (clipped and rotated) `TEM_array` to be used in optimization.

`im_shape` (`tuple`): Shape of `im_analyzed`.

`len_pix` (`float`): Length of a pixel of TEM image in Angstrom.

`row` (`int`): Number of rows of unit cell to be analyzed.

`col` (`int`): Number of columns of unit cell to be analyzed.

`unit_cell_image` (`np.ndarray`): 2-dimensional numpy array of unit cell image.

`tf_unit_cell_image` (`tf.tensor`): 2-dimensional tensor of unit cell image to be used in optimization.

`lattices` (`np.ndarray`): It contains the upper left coordinates of each lattice point. The shape is (`row`, `col`, 2), where `lattices[i,j,0]` and `lattices[i,j,1]` are x and y coordinates of the lattice point of the unit cell at _i_ th row and _j_ th column, respectively.

`lattice_num` (`int`): Total number of lattice points in `lattices`. Equivalent to `row`*`col`.



`base_dir` (`str`): `TEM_lattice_image_analyzer ` will load data from this directory and save data into this directory. The format should be `f"{actual directory name}/"`.

`sample` (`str`): `TEM_lattice_image_analyzer ` will save all data with the name of `f"data file name_{sample}.ext"`.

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

`Atom_positions_dic` (`dict`): Dictionary whose keys are the names of symmetrically distinctive atoms in the unit cell, and the values are lists of corresponding atomic coordinates [x, y] in the ratio of the lattice constants.

`posit_pix` (`list`): List version of `Atom_positions_dic`. Each element is a numpy array containing the atomic coordinates [x, y] in the ratio of the lattice constants, like value lists of `Atom_positions_dic`, for each symmetrically distinctive atom.

`atom_num_list` (`list`): List of integers, which are the number of each symmetrically distinctive atom in the unit cell. In other words, each element is the length of the value list in `Atom_positions_dic`.

`atom_num_in_unit_cell` (`int`): Total number of atoms in the unit cell.

`atom_name_list` (`list`): List of symmetrically distinctive atom names in the unit cell. In other words, each element is the key of `Atom_positions_dic`.

`peak_finder_pad_size_list` (`list`): Pad for peak finder is an area to be explored to find a peak. Based on the given tentative position in pixels (x, y), a pad is generated in the neighborhood of the tentative position in a way (x - pad_size:x + pad_size + 1, y - pad_size:y + pad_size + 1). And the peak finder searches for a pixel showing the intensity peak in the area. Pad size might need to be varaied depends on the atom type. `peak_finder_pad_size_list` is the list of pad_size for each symmetrically distinctive atom in `Atom_positions_dic`.
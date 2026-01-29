`lattices` (`np.ndarray`): It contains every lattice point (the upper left coordinates of the unit cell). The shape is (`row`, `col`, 2), where `lattices[i,j,0]` and `lattices[i,j,1]` are x and y coordinates of the lattice point on _i_ th row and _j_ th column, respectively.

`lattice_num` (`int`): Total number of lattice points in `lattices`. Equivalent to `row`*`col`.

`Atom_positions_dic` (`dict`): Dictionary whose keys are the names of symmetrically distinctive atoms in the unit cell, and the values are lists of corresponding atomic coordinates [x, y] in the ratio of the lattice constants.

`posit_pix` (`list`): List version of `Atom_positions_dic`. Each element is a numpy array containing the atomic coordinates [x, y] in the ratio of the lattice constants, like value lists of `Atom_positions_dic`, for each symmetrically distinctive atom.

`atom_num_list` (`list`): List of integers, which are the number of each symmetrically distinctive atom in the unit cell. In other words, each element is the length of the value list in `Atom_positions_dic`.

`atom_num_in_unit_cell` (`int`): Total number of atoms in the unit cell.

`atom_name_list` (`list`): List of names of symmetrically distinctive atoms in the unit cell. In other words, each element is the key of `Atom_positions_dic`.

`peak_finder_pad_size_list` (`list`): Pad for peak finder is an area to be explored to find a peak. Based on the given tentative position in pixels (x, y), a pad is generated in the neighborhood of the tentative position in a way (x - pad_size:x + pad_size + 1, y - pad_size:y + pad_size + 1). Hence, the pad shape is (2*pad size + 1, 2*pad size + 1). And the peak finder searches for a pixel showing the intensity peak in the area. Pad size might need to be varied depending on the atom type. `peak_finder_pad_size_list` is the list of pad sizes for each symmetrically distinctive atom in `Atom_positions_dic`.

`posit_pix_peaks` (`list`): `posit_pix`, but each atomic position was refined by the peak finder.

`pad_size_list` (`list`): Pads will be generated in the same manner as `peak_finder_pad_size_list`. But here, it defines pad sizes for the Gaussian fitting.

`tfv_dposit` (`tf.Variable`): This is positional modulation to be optimized through a Gaussian fitting to the atomic positions in `posit_pix_peaks`. The shape is (2, atom_num_in_unit_cell), where `tfv_dposit[0]` and `tfv_dposit[1]` have the positional modulation to the x and y coordinates, respectively. Different atom types (atoms have different keys in `Atom_positions_dic`) are separated by index ordering. For example, `tfv_dposit[:,:n_atom1]` is allocated to atom1, and `tfv_dposit[:,n_atom1:n_atom2]` is allocated to atom2, and so on, where n_atom1 and n_atom2 are the number of atom1 and atom2 in the unit cell, respectively.

`tfv_unit_cell_params` (`tf.Variable`): This is the Gaussian parameters to be optimized through a Gaussian fitting for each atom type in `Atom_positions_dic`. The shape is (4, n), where n is the number of atom types in `Atom_positions_dic`. `tfv_unit_cell_params[0], tfv_unit_cell_params[1], tfv_unit_cell_params[2], and tfv_unit_cell_params[3],` correspond to Gaussian amplitude, Gaussian width along x, Gaussian width along y, and rotation angle of the Gaussian function, respectively.

`Fixed_params` (`list`): You can fix specific Gaussian parameters for a specific atom type. The element is a form of [param index, atom index]. For param indices, 0, 1, 2, and 3 for Gaussian amplitude, Gaussian width along x, Gaussian width along y, and rotation angle of the Gaussian function, respectively. With the atom indices, you will refer to the atom type in the key of `Atom_positions_dic`. For example, if you put like `Fixed_params = [[1,1], [2,3]]`, the Gaussian width along x of the atom with index 1 and the Gaussian width along y of the atom with index 3 will be fixed in the optimization.

`atom_resolved_positions` (`list`): It has numpy arrays with the shape (2, n) for each atom type, where the shape[0] stands for x and y coordinate, and shape[1] stands for the number of atoms for each atom type. 

`atom_resolved_params` (`list`): It has numpy arrays with the shape (4, n) for each atom type, where the shape[0] stands for Gaussian amplitude, Gaussian width along x, Gaussian width along y, and rotation angle of the Gaussian function in order, and shape[1] stands for the number of atoms for each atom type. 

`positions` (`np.ndarray`): This is a numpy array with the shape (2,n), where shape[0] stands for x and y coordinates and shape[1] is the number of all atoms to be analyzed. Different atom types (atoms have different keys in `Atom_positions_dic`) are separated by index ordering. For example, `positions[:,:n_atom1]` is allocated to atom1, and `positions[:,n_atom1:n_atom2]` is allocated to atom2, and so on, where n_atom1 and n_atom2 are the number of atom1 and atom2, respectively.  And, for a specific atom, the atomic positions in the unit cell on the first row and first column (the upper left unit cell) have the smallest indices, followed by left to right (keeping row and going to the column on the right side), followed by the next row. `positions` is generated by combining `lattices`, `posit_pix_peaks`, and `tfv_dposit`.

`positions_peak` (`np.ndarray`): Corrected version of `positions` by peak finder.

`params` (`np.ndarray`): This is a numpy array with the shape (4,n), where shape[0] stands for Gaussian amplitude, Gaussian width along x, Gaussian width along y, and rotation angle of the Gaussian function, and shape[1] is the number of all atoms. The indexing order of atoms is the same as that of `positions`. `params` is generated from `tfv_unit_cell_params`.

`tfv_dpositions` (`tf.Variable`): This is positional modulation to be optimized through a Gaussian fitting to the atomic positions in `positions_peak`. The shape is the same as `positions` or `positions_peak`.

`tfv_params` (`tf.Variable`): This is the Gaussian parameters to be optimized through a Gaussian fitting for each atom. The shape is (4, n). The shape[0] stands for the Gaussian amplitude, the Gaussian width along x, the Gaussian width along y, and the rotation angle of the Gaussian function in order. The shape[1] stands for each atom, matched with `tfv_dpositions`.







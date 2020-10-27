The `Model3` format (or so it is referred to in the source of SILENT HILL 2) is the model file format used throughout SILENT HILL 2 and 3. The file type is a binary format that contains data such as the skeleton, textures etcetera. Each file has the extension `.mdl`.

The first block of data in the file is 96-bytes long, and stores information about the `.mdl` file itself.

The next struct contains information about the model data itself:

```cpp
struct Model
{
	unsigned int id;
	unsigned int revision;
	unsigned int initial_matrices_offset;
	unsigned int n_skeletons;
	unsigned int skeleton_structure_offset;
	unsigned int n_skeleton_pairs;
	unsigned int skeleton_pairs_offset;
	unsigned int default_pcms_offset;
	unsigned int n_vu1_parts;
	unsigned int vu1_parts_offset;
	unsigned int n_vu0_parts;
	unsigned int vu0_parts_offset;
	unsigned int n_texture_blocks;
	unsigned int texture_blocks_offset;
	unsigned int n_text_poses;
	unsigned int text_poses_offset;
	unsigned int text_pos_params_offset;
	unsigned int n_cluster_nodes;
	unsigned int cluster_nodes_offset;
	unsigned int n_clusters;
	unsigned int clusters_offset;
	unsigned int n_func_data;
	unsigned int func_data_offset;
	unsigned int hit_offset;
	unsigned int box_offset;
	unsigned int flag;
	unsigned int relative_matrices_offset;
	unsigned int relative_transes_offset;
	unsigned int reserved_1c;
	unsigned int reserved_1d;
	unsigned int reserved_1e;
	unsigned int reserved_1f;
};
```

These fields have the following meaning:

| Field                     | Description 
| --------------------------| ----------- 
| id                        | Magic Number. Always 0xFFFF0003
| revision                  | Version number of this `.mdl`. 3 on PS2, 4 on PC
| initial_matrices_offset   | Offset to the initi
| n_skeletons               | Number of skeletons contained in this file
| skeleton_structure_offset | Offset to the root `shSkeleton` structure
| n_skeleton_pairs          | Number of skeletons pairs (???)
| skeleton_pairs_offset     | Offset to the skeleton pairs
| default_pcms_offset       | ?
| n_vu1_parts               |
| vu1_parts_offset          |
| n_vu0_parts               |
| vu0_parts_offset          |
| n_texture_blocks          |
| texture_blocks_offset     |
| n_text_poses              |
| text_poses_offset         |
| text_pos_params_offset    |
| n_cluster_nodes           |
| cluster_nodes_offset      |
| n_clusters                |
| clusters_offset           |
| n_func_data               |
| func_data_offset          |
| hit_offset                |
| box_offset                |
| flag                      | No idea. Some kind of information related to model in game?
| relative_matrices_offset  |
| relative_transes_offset;  |
| reserved_1c;              | Reserved for future use
| reserved_1d;              | Reserved for future use
| reserved_1e;              | Reserved for future use

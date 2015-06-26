
## To run on a specific database:

### 	1). server output  
	This output has the binner db as line[0]
	#need to include --server_out and --db [arg]
	python process_classifier_count.py  gg_99_key-EDIT.txt 11168X10_S044-JA_150129_D00294_0156_AC6E82ANXX_7-pe_combo.std_classifier.txt 11168X10_S044-JA_150129_D00294_0156_AC6E82ANXX_7-pe_combo.std_classifier --server_out --db bacterial
	python process_classifier_count.py  [key_file] [classifier_file] [output root path] --server_out --db [binner name ( bacterial, viral, human, fungal) ]


###  	2) generic database of your creation
 	Classified/ unclassified flag (C/U) is line[0]
	python process_classifier_count.py  [key_file] [classifier_file] [output root path]



## Output:
	Scipts will create a two output files, with the output being [output root path] + _raw_cnts.txt and _full_cnts.txt 
		*_raw_cnts.txt - raw count of the reads classified to particular taxonomic node
		*_full_cnts.txt  - counts are perpetuated throughout the taxonomy until we hit the root. 

## Generating count matrices for a full experiment
		
generate_count_matrix.py

	dir         directory with count tables
	out         output file for final combined count table 
	file_flag   file flag for globbing the correct count files  

	python generate_count_matrix.py ~/dir final_matrix.txt human_raw_cnt.txt

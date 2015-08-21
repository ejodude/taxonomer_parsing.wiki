## Description


My scripts run using a key file. This was a file format that Keith created that builds a table to translate the tax ids into a human readable format for taxonomic nodes. 

Finally, we can join sample data together into a data matrix for a whole experiment. 

All files have python docstrings that are printed with:

python [ python script ] -h

## making key files
I have some scripts that can prepare the key file if one is not supplied... 
I also have pre-compiled versions in the diretcory currently for the viral and human databases:

    generate_key_file.py 
    #Creates the taxid map and seq_id map to be used by taxonomer from sti / tri file.  

    modify_key_file_names.py 
    #script cleans up the taxonomer results for the server databases. translates 
    #sti number into the actual taxonomic path. prints results to std out


##pre-compiled key files:
    gg_99_key-EDIT.txt #bacterial key
    human_transcripts_key.txt #human transcript key
    #currently I do not have files for the fungal (due to some issues with the database)
    #and the viral sequences


##generating summary data for a sample: 

### generating summary counts for a sample:

    server_bin_and_class_summary.py
    #This script will generate binner and classifier counts for default taxonomer
    #databases. Makes a summary table for total number of reads binned and
    #classified for normalization and data summarization.


### generating tax ID counts for a sample:

process_classifier_count.py #run taxonomy count parsing for a taxonomer output file. 

process_classifier_count-TIES.py #run taxonomy count parsing for a tied taxonomer output file. 

### To run on a specific database:

#### 	server output  
	This output has the binner db as line[0]
	#need to include --server_out and --db [arg]
	python process_classifier_count.py  gg_99_key-EDIT.txt 11168X10_S044-JA_150129_D00294_0156_AC6E82ANXX_7-pe_combo.std_classifier.txt 11168X10_S044-JA_150129_D00294_0156_AC6E82ANXX_7-pe_combo.std_classifier --server_out --db bacterial
	python process_classifier_count.py  [key_file] [classifier_file] [output root path] --server_out --db [binner name ( bacterial, viral, human, fungal) ]

## generating counts for a sample
####  	generic database of your creation
 	Classified/ unclassified flag (C/U) is line[0]
	python process_classifier_count.py  [key_file] [classifier_file] [output root path]



### Output:
	Scipts will create a two output files, with the output being [output root path] + _raw_cnts.txt and _full_cnts.txt 
		*_raw_cnts.txt - raw count of the reads classified to particular taxonomic node
		*_full_cnts.txt  - counts are perpetuated throughout the taxonomy until we hit the root. 



## Generating count matrices for a full experiment
		
generate_count_matrix.py

	dir         directory with count tables
	out         output file for final combined count table 
	file_flag   file flag for globbing the correct count files  

	python generate_count_matrix.py ~/dir final_matrix.txt human_raw_cnt.txt

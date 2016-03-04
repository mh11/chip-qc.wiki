Basic example pipeline for impatient people:

Create tab separated manifest file with the **required** headers names:

    EXPERIMENT_ID   URI   HISTONE   CELL
    EXPID0001   /local/path/to/file_1.bw   H3K27ac   my_cell
    EXPID0002   ftp://my-file.store/file_2.bw   H3K27ac  another_cell
    EXPID0003   http://my-file.web/file_3.bw   H3K27ac   Input
    ...
Load manifest file

    chipqc load -f manifest.txt
Look at the loaded information

    chipqc list -l
    # or more detailed information
    chipqc list -L
Filter BigWig files based on predefined regions in a BigBed file

    chipqc filter -r /my/regions/of/interest.bb
    # or skip this step
    chipqc filter --skip
Look at the status of listed files

    chipqc list -f
    # or for more details
    chipqc list -F
Run all correlations between files (all vs all)

    chipqc correlate
    # or for specific jobs
    chipqc correlate -c <id>
    # or specific number of jobs (e.g. 100 jobs starting with 1)
    chipqc correlate -c <id> -l 100
To create PCA plots, additional annotations are required to group experiments. For this, create an annotation file with the columns HISTONE and CELL

    EXPERIMENT_ID   HISTONE   CELL
    EXPID0001   H3K27ac   my_cell
    EXPID0002   H3K27ac  another_cell
    EXPID0003   H3K27ac   Input
    ...
which are then loaded and used to create the plot

    # add annotations
    chipqc load -a manifest_pca_annotation.txt
    # create PCA plots
    chipqc pca -A HISTONE -B CELL
Done
    
 
    
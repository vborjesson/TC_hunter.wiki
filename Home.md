# TC_hunter

## TC-hunter identifies transgenic insertion sites within host genome

TC-hunter searches for transgenic insertion sites in a host genome and returns figures and a report to support these findings. 

There's two programs; **TC_hunter** and **TC_hunter_BWA**. 

- ![#ffcc33](https://placehold.it/15/ffcc33/000000?text=+) **TC_hunter.nf**

Accepts one or several aligned BAM files (mapped to both host and transgenic sequence) as input. 
TC-hunter then identifies anchors and chimeric reads that maps to both host and transgenig sequence.    

- ![#f03c15](https://placehold.it/15/a4d3ac/000000?text=+) **TC_hunter_BWA.nf**

TC_hunter_BWA accepts raw pair end fastq files (from one or several samples) as input and performes BWA MEM alignment before searching for trasgenic insertion site.       

![](Plots/TC_hunter_pipeline.png)






## Software Dependencies

* Nextflow v.19.01.0          		           		     
* BWA MEM v.0.7.5a (only if you run TC_hunter_BWA.nf)              	         		
* Samtools v.1.9                	   	    		
* R v.3.5.1          			      
* python v.2.7.11        					             	        	    	
* igv v.2.1.7 (You can choose to run this separately fom the pipeline)        	          			




## Create a list of samples per population:

See below ALL and change the specific locations as I see there is an error with the split (,a...). I corrected the ALL.etc

Iceland:
`awk '{split(,a,"/"); print a[11]}' Iceland_bamlist.txt | awk '{split(,b,"."); print b[1]}' > Iceland.labels`

North Sea:
`awk '{split(,a,"/"); print a[11]}' NorthSea_bamlist.txt | awk '{split(,b,"."); print b[1]}' > NorthSea.labels`

Norway:
`awk '{split(,a,"/"); print a[11]}' Norway_bamlist.txt | awk '{split(,b,"."); print b[1]}' > Norway.labels`

Faroe Islands:
`awk '{split(,a,"/"); print a[11]}' FaroeIslands_bamlist.txt | awk '{split(,b,"."); print b[1]}' > FaroeIslands.labels`

ALL:
`awk -F'/' '{split($NF,b,"."); print b[1]}' bamlist.txt > ALL.labels`


## Calculate the coverage per individual, using the counts:

`for f in *counts.gz; do zcat "$f" | tail -n +2; done | gzip -c > merged.counts.gz`

Note: use below if file has a header:

`zcat /home/projects/dp_00007/people/bmen/Sandeel2/test4/angsd/snp_calling_global/merged.counts.gz | tail -n +2 | gawk ' {for (i=1;i<=NF;i++){a[i]+=$i;++count[i]}} END{ for(i=1;i<=NF;i++){print a[i]/count[i]}}' | paste /home/projects/dp_00007/people/bmen/Sandeel2/test4/docs/ALL.labels - | awk '{split($1,b,"-"); print b[1]"\t"}' > /home/projects/dp_00007/people/bmen/Sandeel2/test4/scripts_results/all.GL-RealCoverage.txt`

Or a bit more fancy:

`zcat /home/projects/dp_00007/people/bmen/Sandeel2/NorthSea_2/angsd/snp_calling_global/merged.counts.gz \`
  `| tail -n +2 \`
  `| gawk '{ for (i=1;i<=NF;i++){ a[i]+=$i; count[i]++ } }`
         `END { for(i=1;i<=NF;i++){ printf "%.6f\n", a[i]/count[i] } }' \`
  `| paste /home/projects/dp_00007/people/bmen/Sandeel2/NorthSea_2/docs/ALL.labels - \`
  `| awk -F'\t' '{ split(,b,"-"); print b[1] "\t"  }' \`
  `> /home/projects/dp_00007/people/bmen/Sandeel2/NorthSea_2/scripts_results/all.GL-RealCoverage.txt`

Otherwise, if the file does NOT have a header, use this:

`zcat /home/projects/dp_00007/people/bmen/Sandeel2/test4/angsd/snp_calling_global/merged.counts.gz | gawk ' {for (i=1;i<=NF;i++){a[i]+=$i;++count[i]}} END{ for(i=1;i<=NF;i++){print a[i]/count[i]}}' | paste /home/projects/dp_00007/people/bmen/Sandeel2/test4/docs/ALL.labels - | awk '{split(,b,"-"); print b[1]"\t"}' > /home/projects/dp_00007/people/bmen/Sandeel2/test4/scripts_results/all.GL-RealCoverage.txt`


## Calculate missing data per individual:

`N_SITES=`cat /home/projects/dp_00007/people/bmen/Sandeel2/test4/angsd/snp_calling_global/combined.subsetted.beagle | tail -n +2 | wc -l``

`cat /home/projects/dp_00007/people/bmen/Sandeel2/test4/angsd/snp_calling_global/combined.subsetted.beagle | tail -n +2 | perl /home/projects/dp_00007/apps/Scripts/call_geno.pl --skip 3 | cut -f 4- | awk '{ for(i=1;i<=NF; i++){ if($i==-1)x[i]++} } END{ for(i=1;i<=NF; i++) print i"\t"x[i] }' | paste /home/projects/dp_00007/people/bmen/Sandeel2/test4/docs/ALL.labels - | awk -v N_SITESawk="$N_SITES" '{print "\t""\t"*100/N_SITESawk}' | awk '{split(,b,"-"); print b[1]"\t"}' > /home/projects/dp_00007/people/bmen/Sandeel2/test4/scripts_results/all.GL-MissingData.txt`

##### Note: Call_geno.pl: to calculate missing data. This is the command to obtain a file with a line per individual. I run it over the subsetted beagle file.

## Create a list of missing data:

`N_SITES=`zcat /home/projects/dp_00007/people/geopac/Analyses/Turbot/Turbot_ANGSD/BSG_Turbot--AllSamples_Ind30_SNPs.beagle.gz | tail -n +2 | wc -l``
`zcat /home/projects/dp_00007/people/geopac/Analyses/Turbot/Turbot_ANGSD/BSG_Turbot--AllSamples_Ind30_SNPs.beagle.gz | tail -n +2 | perl /home/projects/dp_00007/apps/Scripts/call_geno.pl --skip 3 | cut -f 4- | awk '{ for(i=1;i<=NF; i++){ if($i==-1)x[i]++} } END{ for(i=1;i<=NF; i++) print i"\t"x[i] }' | paste /home/projects/dp_00007/people/geopac/Analyses/Turbot/Turbot_Lists/BSG_Turbot--AllSamples.labels - | awk -v N_SITESawk="$N_SITES" '{print "\t""\t"*100/N_SITESawk}' | awk '{split(,b,"-"); print b[1]"\t"}' > /home/projects/dp_00007/people/geopac/Analyses/Turbot/Turbot_Stats/BSG_Turbot--AllSamples_Ind30_SNPs.GL-MissingData.txt`
`

## TO be checked
Create the average coverage per sample: I modified the following script https://github.com/LuciaRT/code-bees/blob/master/calculate-average-coverage-per-individual.py 
Usage: python calculate-average-coverage-per-individual.py OX465150.1.depthSample ../../docs/ALL.labels

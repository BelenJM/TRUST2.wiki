Create the list of samples per population:

Iceland:
`awk '{split(,a,"/"); print a[11]}' Iceland_bamlist.txt | awk '{split(,b,"."); print b[1]}' > Iceland.labels`

North Sea:
`awk '{split(,a,"/"); print a[11]}' NorthSea_bamlist.txt | awk '{split(,b,"."); print b[1]}' > NorthSea.labels`

Norway:
`awk '{split(,a,"/"); print a[11]}' Norway_bamlist.txt | awk '{split(,b,"."); print b[1]}' > Norway.labels`

Faroe Islands:
`awk '{split(,a,"/"); print a[11]}' FaroeIslands_bamlist.txt | awk '{split(,b,"."); print b[1]}' > FaroeIslands.labels`

ALL:
`awk '{split(,a,"/"); print a[11]}' bamlist.txt | awk '{split(,b,"."); print b[1]}' > ALL.labels`

Create a list of missing data:
`N_SITES=`zcat /home/projects/dp_00007/people/geopac/Analyses/Turbot/Turbot_ANGSD/BSG_Turbot--AllSamples_Ind30_SNPs.beagle.gz | tail -n +2 | wc -l`
zcat /home/projects/dp_00007/people/geopac/Analyses/Turbot/Turbot_ANGSD/BSG_Turbot--AllSamples_Ind30_SNPs.beagle.gz | tail -n +2 | perl /home/projects/dp_00007/apps/Scripts/call_geno.pl --skip 3 | cut -f 4- | awk '{ for(i=1;i<=NF; i++){ if($i==-1)x[i]++} } END{ for(i=1;i<=NF; i++) print i"\t"x[i] }' | paste /home/projects/dp_00007/people/geopac/Analyses/Turbot/Turbot_Lists/BSG_Turbot--AllSamples.labels - | awk -v N_SITESawk="$N_SITES" '{print $1"\t"$3"\t"$3*100/N_SITESawk}' | awk '{split($1,b,"-"); print b[1]"\t"$0}' > /home/projects/dp_00007/people/geopac/Analyses/Turbot/Turbot_Stats/BSG_Turbot--AllSamples_Ind30_SNPs.GL-MissingData.txt
`

Create the average coverage per sample: I modified the following script https://github.com/LuciaRT/code-bees/blob/master/calculate-average-coverage-per-individual.py 
Usage: python calculate-average-coverage-per-individual.py OX465150.1.depthSample ../../docs/ALL.labels
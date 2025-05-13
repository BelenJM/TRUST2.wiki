I first created a tmp folder in the temporary folder where my conda environments will be saved
mkdir -p -m 700 /tmp/bmen/.conda/pkgs
echo mkdir -p -m 700 /tmp/bmen/.conda/pkgs
echo "mkdir -p -m 700 /tmp/bmen/.conda/pkgs" >> ~/.bashrc # to make sure I am the only one who can access the folder and does not disappear in any clean up of the temp folder
cat ~/.bashrc
top -cu bmen

To run grenepipe at Computerome:
1) mamba activate grenepipe (from the folder where you have installed grenepipe) 

2) snakemake --use-conda --directory /home/projects/dp_00007/people/bmen/Sandeel2/test3

If the executor cluster-generic needs to be used within snakemake, first need to run this command:
conda install snakemake-executor-plugin-cluster-generic # already with the environment activated
# https://snakemake.github.io/snakemake-plugin-catalog/plugins/executor/cluster-generic.html

and then it is possible to run the executor type (in our case, pbs-torque) defining a script within the profile folder:

snakemake --use-conda --conda-frontend mamba --directory /home/projects/dp_00007/people/bmen/Sandeel2/test6 --rerun-triggers mtime --scheduler greedy --printshellcmds --snakefile /home/projects/dp_00007/people/bmen/loco-pipe-0.1.0/workflow/pipelines/loco-pipe.smk --profile /home/projects/dp_00007/people/bmen/loco-pipe-0.1.0/workflow/profiles/pbs-torque/ --cores 40 &> >(tee snakemake13052025.out)

--cluster-generic-submit-cmd "qsub -A dp_00007 -V -N {rule}.{jobid} -l nodes=1:ppn=40,mem=175,walltime=50:00:00 -e logs/{jobid}_snakemake.err -o logs/{jobid}_snakemake.log"


To run locopipe at Computerome:

1a)  mamba env create -f ../loco-pipe-0.1.0/workflow/envs/loco-pipe.yaml -p ./loco-pipe/locopipe_env_3

(if needed to uninstall any environments, we can do: rm -rf  /home/projects/dp_00007/people/bmen/Sandeel2/loco-pipe/locopipe_env_2 &)

1b) define the path to the software files: SOFTWARE_DIR=/home/projects/dp_00007/people/bmen/loco-pipe-0.1.0

2. conda activate /home/projects/dp_00007/people/bmen/Sandeel2/loco-pipe/locopipe_env_3

2 (optional, if needed: ) conda config --set channel_priority flexible

3. bash $SOFTWARE_DIR/loco-pipe/toyfish/prepare.sh

4. snakemake   --use-conda   --conda-frontend mamba   --directory $SOFTWARE_DIR/toyfish   --rerun-triggers mtime   --scheduler greedy   --printshellcmds   --snakefile $SOFTWARE_DIR/workflow/pipelines/loco-pipe.smk   --cores 40 -n
(4b.) snakefile needs to run in Torque using the profile of pbs-torque:
https://github.com/snakemake-profiles/pbs-torque. First, we need to activate the conda environment, install cookiecutter (conda install cookiecutter) and follow the steps here at the github.



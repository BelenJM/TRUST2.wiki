I first created a tmp folder in the temporary folder where my conda environments will be saved
mkdir -p -m 700 /tmp/bmen/.conda/pkgs
echo mkdir -p -m 700 /tmp/bmen/.conda/pkgs
echo "mkdir -p -m 700 /tmp/bmen/.conda/pkgs" >> ~/.bashrc # to make sure I am the only one who can access the folder and does not disappear in any clean up of the temp folder
cat ~/.bashrc
top -cu bmen

To run grenepipe at Computerome:
1) mamba activate grenepipe (from the folder where you have installed grenepipe) 

2) snakemake --use-conda --directory /home/projects/dp_00007/people/bmen/Sandeel2/test3
 


To run locopipe at Computerome:

1a)  mamba env create -f ../loco-pipe-0.1.0/workflow/envs/loco-pipe.yaml -p ./loco-pipe/locopipe_env_3

(if needed to uninstall any environments, we can do: rm -rf  /home/projects/dp_00007/people/bmen/Sandeel2/loco-pipe/locopipe_env_2 &)

1b) define the path to the software files: SOFTWARE_DIR=/home/projects/dp_00007/people/bmen/loco-pipe-0.1.0

2. conda activate /home/projects/dp_00007/people/bmen/Sandeel2/loco-pipe/locopipe_env_3

2 (optional, if needed: ) conda config --set channel_priority flexible

3. bash $SOFTWARE_DIR/loco-pipe/toyfish/prepare.sh

4. snakemake   --use-conda   --conda-frontend mamba   --directory $SOFTWARE_DIR/toyfish   --rerun-triggers mtime   --scheduler greedy   --printshellcmds   --snakefile $SOFTWARE_DIR/workflow/pipelines/loco-pipe.smk   --cores 40 -n


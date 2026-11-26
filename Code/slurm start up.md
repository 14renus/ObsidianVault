tags: #slurm

### flags
-c 8 : 8 cpus
-c 8 -p gpu: gpu node with 8/cpus
--time=10:00:00 : timeout
--nodelist=node026
--gres gpu:a100:1
### Interactive session
output in terminal

salloc -c 8
### Run job
output in terminal

srun -c 8 python -m geoarches.evaluation.eval_multistep --pred_dir /scratch/resingh/weather/data/ifs_ens/


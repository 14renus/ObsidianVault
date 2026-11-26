## slurm job

squeue -m
ssh node

```shell
ps -u$USER -o %cpu,rss,args
```
- rss shows ram usage
- `ps` reports memory used in kilobytes

realtime
 - top -u resingh


## notebook

```python
pip install memory_profiler

%load_ext memory_profiler
```

```python
>>> x = torch.randn(200,1)
>>> y = torch.randn(1,200)
>>> %memit z = x*y
peak memory: 286.85 MiB, increment: 0.31 MiB

>>> x = torch.randn(200,1).expand(-1,200)
>>> y = torch.randn(1,200).expand(200,-1)
>>> %memit z = x*y
peak memory: 286.86 MiB, increment: 0.00 MiB
```
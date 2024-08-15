- If the job name is longer than 30 characters, change the number in `%.30j` to the larger one.


1. The current user's submission

```shell
# All nodes
squeue --format="%.18i %.9P %.30j %.8u %.8T %.10M %.9l %.6D %R" --me

# Specific node
squeue --format="%.18i %.9P %.30j %.8u %.8T %.10M %.9l %.6D %R" --partition=partition
```

2. All users' submission

```shell
# All nodes
squeue --format="%.18i %.9P %.30j %.8u %.8T %.10M %.9l %.6D %R"

# Specific node
squeue --format="%.18i %.9P %.30j %.8u %.8T %.10M %.9l %.6D %R --partition=partition"
```
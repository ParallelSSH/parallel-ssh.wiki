Welcome to the parallel-ssh wiki!

Here are some common recipes showing real world use cases of `ParallelSSH`.

## Run puppet on a bunch of hosts, show output check exit codes

```
from pssh import ParallelSSHClient, utils
utils.enable_host_logger()
hosts = ['host1', 'host2', 'host3', 'host4', 'host5']
client = ParallelSSHClient(hosts)
output = client.run_command('puppet agent -t --show_diff', sudo=True)
```

When `run_command` returns, commands have started successfully. Failure exceptions are raised by `run_command`.

Next, wait for all commands to finish and gather exit codes. 

Output from each host as it comes in is printed via the `host_logger` logger that was enabled.

### Wait for all commands to finish and gather exit codes

`client.join(output)`

Stdout is not read as we have enabled host logger to print output for us automatically as it comes in.

### Check exit codes for all hosts

```
for host in output:
    exit_code = output[host]['exit_code']
    if exit_code:
        print "Host %s returned non-zero exit code %s" % (host, exit_code,)
```

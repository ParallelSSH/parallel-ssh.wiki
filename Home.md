Welcome to the parallel-ssh wiki!

Here are some common recipes showing real world use cases of `ParallelSSH`.

## Run puppet on a bunch of hosts, show output check exit codes

```
from pssh import ParallelSSHClient
hosts = ['host1', 'host2', 'host3', 'host4', 'host5']
client = ParallelSSHClient(hosts)
output = client.run_command('puppet agent -t --show_diff', sudo=True)
```

When `run_command` returns, commands have started successfully. Failure exceptions are raised by `run_command`.

Next, wait for all commands to finish. 

Output from each host as it comes in is printed via the `host_logger` logger.

`client.pool.join()`

Check exit codes for all hosts.
```
for host in output:
    exit_code = client.get_exit_code(output[host])
    if exit_code:
        print "Host %s returned non-zero exit code %s" % (host, exit_code,)
```

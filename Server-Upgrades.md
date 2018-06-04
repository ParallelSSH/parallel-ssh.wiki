# Connecting to multiple servers, multiple commands per server

Generate two lists using the text files provided, `server_list.txt` and `commands.txt`.

Each line in the files will be added as an element in the respective list.

Servers IPs/hostnames should be listed in `server_list.txt` file as one IP/hostname per each line.

Commands to be executed should be added in the same manner to the file `commands.txt`, one per line.

```python
from __future__ import print_function

from pssh.clients import ParallelSSHClient

def upgrade(server_list_file, commands_file, user=None, sudo=True):
    with open(server_list_file) as fh:
        hosts = [l.strip() for l in fh.readlines()]
    with open(commands_file) as fh:
        commands = [l.strip() for l in fh.readlines()]
    client = ParallelSSHClient(hosts, user=user)
    for command in commands:
        output = client.run_command(command, sudo=sudo)
        client.join(output)
 
        for host, host_out in output:
            for line in host_out.stdout:
                print("Host :  %s  ---  Command : \"%s\" : '\n\n' %s '\n'"  % (
                      host, command, line))
             print("Host %s exit code: %s" % (host, host_out.exit_code))

if __name__ == "__main__":
    upgrade('server_list.txt', 'commands.txt')
    # Optionally provide user and/or sudo flags
    # upgrade('server_list.txt', 'commands.txt', user='root', sudo=False)
```
# Switch-case Script to perform checks on Cisco and Juniper Devices:

```python
#!/usr/bin/python

import paramiko
import getpass
import os
import datetime

now = datetime.datetime.now()

crq = raw_input("Enter your change request number: ")
username = raw_input("Enter your login Username: ")
password = getpass.getpass("Enter your login Password: ")

# Open user selected file for reading (host file)
host_file = open("hosts.txt", 'r')

# Starting from the beginning of the file
host_file.seek(0)

# Reading each line (hostname) in the file
host_list = host_file.readlines()

# Closing the file
host_file.close()

# Open user selected file for reading (pre-checks file)
prechecks_file = open("pre-checks.txt", 'r')

# Starting from the beginning of the file
prechecks_file.seek(0)

# Reading each line (hostname) in the file
prechecks_list = prechecks_file.readlines()

# Closing the file
prechecks_file.close()
cwd = os.getcwd()

crq_dir = cwd + "/" + crq
if os.path.exists(crq_dir):
 print(crq_dir + "already exists")
else:
   make_dir = os.mkdir(crq_dir)

for host in host_list:
 device_wpsace = host.strip()
 device = device_wpsace.split(":")
 print device[0]
 print device[1]
 if device[1] == "juniper":
     conn = paramiko.SSHClient()
     conn.set_missing_host_key_policy(paramiko.AutoAddPolicy())
     conn.connect(device[0], 22, username, password)
     for cmd in prechecks_list:
         stdin, stdout, stderr = conn.exec_command(cmd.strip())
         status = stdout.channel.exit_status_ready()
         if status == 0:
             session_output = stdout.read()
             fh = open(crq_dir + "/" + device[0] + "-" + now.strftime('%d-%b-%Y-%H-%M-%S'), "a")
             # fh.write("These pre-check are for the device: " + host.strip() + "\n")
             fh.write("command is: " + cmd.strip() + "\n")
             fh.write("\n")
             fh.write("\n")
             fh.write(session_output)
             fh.write("\n")
             fh.write("\n")
             fh.close()
 elif device[1] == "cisco":
     print ("Cisco device:")
```
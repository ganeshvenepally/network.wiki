# Python Programming for Network Automation
## Script to check Established bgp neighbors on Juniper:

#!/usr/bin/python

import paramiko
import getpass

password = getpass.getpass('Enter passowrd: ')


#Open user selected file for reading (IP addresses file)
host_file = open('hosts.txt' , 'r')

#Starting from the beginning of the file
host_file.seek(0)

#Reading each line (IP address) in the file
host_list = host_file.readlines()

#print host_list
for host in host_list:
   print ("This out put is from " + host)
   #host.rstrip("\n")
   #Paramiko module usage
   conn = paramiko.SSHClient()
   conn.set_missing_host_key_policy(paramiko.AutoAddPolicy())
   conn.connect(host.strip(), 22, "raotammt", password)
   stdin, stdout, stderr = conn.exec_command('show bgp summary | no-more | match Establ')
   status = stdout.channel.exit_status_ready()
   if status==0:
      mystring = stdout.read()
      print mystring
      #Closing the file
      host_file.close()


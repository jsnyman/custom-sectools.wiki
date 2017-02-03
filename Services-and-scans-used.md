https://bitvijays.github.io/blog/2015/04/09/learning-from-the-field-intelligence-gathering/
https://bitvijays.github.io/blog/2016/03/03/learning-from-the-field-basic-network-hygiene/

#### MSF:
  msfconsole -q -- Starts Metasploit Console quietly
  workspace -a <Engagement_Name> -- Add a new workspace with the engagement name specified
  workspace <Engagement_Name> -- Switch to the new workspace

--> Import a nmap xml file:
  db_import /root/Documents/Project_Location/Engagement_Name/Internal/Site_10.*.*.0_*/nmap_scans/Port_Scan/*.xml

  services -c port,name -u -o /tmp/ports
^ -u is used for only showing ports which are open.

This will write a file in /tmp/ports containing the port number and it’s name. info could also be used to get more information.
  cat /tmp/ports | cut -d , -f2,3 | sort | uniq | tr -d \" | grep -v -E 'port|tcpwrapped' | sort -n

#### FTP
**TCP Port** 21

* msf
  services -p 21 -c info -o /tmp/ftpinfo
  cat /tmp/ftpinfo | cut -d , -f2 | sort | uniq

  use auxiliary/scanner/ftp/ftp_version
  services -p 21 -R

  use auxiliary/scanner/ftp/anonymous
  services -p 21 -R

  use auxiliary/scanner/ftp/ftp_login
  services -p 21 -R

  use auxiliary/scanner/portscan/ftpbounce

* nmap (all included in -sC)
  nmap -sV --script ftp-anon -p 21 10.10.xx.xx
  nmap --script ftp-brute -p 21 10.10.xx.xx
  nmap --script ftp-bounce -p 21 10.10.xx.xx

#### SSH
**TCP Port** 22

* MSF
  use auxiliary/scanner/ssh/ssh_version      --> version scan
  services -p 22 -u -R

  use auxiliary/scanner/ssh/ssh_login         --> brute force
  services -p 22 -u -R

* nmap 3 scripts, not useful
  nmap --script ssh2-enum-algos -p 22 -n 103.206.xx.xx
  nmap --script ssh-hostkey -p 22 -n 103.206.xx.xx --script-args ssh_hostkey=full
  nmap --script sshv1 -p 22 -n 203.134.xx.xx

#### Telnet
**TCP Port** 23

* MSF
  use auxiliary/scanner/telnet/telnet_version     --> version detection
  services -p 23 -u -R

  use auxiliary/scanner/telnet/telnet_login
  services -p 23 -u -R

* nmap
  nmap -p 23 --script telnet-brute --script-args userdb=myusers.lst,passdb=mypwds.lst,telnet-brute.timeout=8s <target>
  nmap -p 23 <ip> --script telnet-encryption

#### SMTP
**TCP Port** 25, 465, 587

* MSF
  use auxiliary/scanner/smtp/smtp_version
  services -p 25 -u -R

  use auxiliary/scanner/smtp/smtp_relay     --> scan for open relay
  services -p 25 -u -R

  use auxiliary/scanner/smtp/smtp_enum      --> user enumeration
  services -p 25 -u -R

* nmap
  nmap -p 25 --script smtp-brute <host>
  nmap --script smtp-commands.nse [--script-args smtp-commands.domain=<domain>] -pT:25,465,587 <host>
  nmap --script smtp-enum-users.nse [--script-args smtp-enum-users.methods={EXPN,...},...] -p 25,465,587 <host>

#### DNS
**TCP ] UDP Port** 53

* MSF
  use auxiliary/gather/dns_bruteforce

  use auxiliary/gather/dns_bruteforce       --> basic info

  use auxiliary/gather/dns_reverse_lookup

  use auxiliary/gather/dns_srv_enum         --> common service record enum
  set domain example.com
  run

  use auxiliary/gather/enum_dns             --> record scanner and enumerator

  use auxiliary/gather/dns_cache_scraper

* nmap
  nmap --script dns-brute www.example.com -sn -n -Pn
  nmap --script=broadcast-dns-service-discovery - p53 <target>
  nmap -sn -Pn ns1.example.com --script dns-check-zone --script-args='dns-check-zone.domain=example.com'
  nmap -sSU -p 53 --script dns-nsid 202.191.xx.xx
  nmap --script dns-zone-transfer --script-args dns-zone-transfer.domain=zonetransfer.me nsztm2.digi.ninja

#### Finger
TCP Port 79

* MSF
  use auxiliary/scanner/finger/finger_users
  services -p 79 -u -R

* finger
  finger root 172.30.xx.xx

* nmap (-sV -sC <target>)
  nmap --script finger -p 79 <host>

#### HTTP
TCP port 80

* whatweb
* nikto
* dirsearch
* cmsscan???
???

Tomcat:
  use auxiliary/scanner/http/tomcat_mgr_login
  services -p 8080 -S "Tomcat Manager" -R
  # Run the scan for other ports also above 8443, 80, 1311, 8081 :)


#### Kerberos | Port 88

nmap -p 88 --script krb5-enum-users --script-args krb5-enum-users.realm='test'


#### POP3
POP3 | Port 110

* MSF
  use auxiliary/scanner/pop3/pop3_version
  services -p 110 -R -u

  use auxiliary/scanner/pop3/pop3_login
  services -p 110 -R -u

* nmap (sC)
  nmap -p 110 --script pop3-capabilities <host>
  nmap -sV --script=pop3-brute <target>


#### RPCInfo | Port 111

#### Ident | Port 113


#### Netbios
** TCP Port** 139, 445
**UDP Port** 137

  * nmap
    nmap --script=broadcast-netbios-master-browser

  * ntbscan
  * enum4linux
    enum4linux -a 192.168.2.55*  : enumerate all the information it can from a remote host

#### SNMP
**UDP Port** 161


* MSF
  use auxiliary/scanner/snmp/snmp_login       --> by community string
  services -p 161 -u -R

  use auxiliary/scanner/snmp/snmp_enum        --> enumerate device for which cs found
  creds -p 161 -R

* snmpcheck
  snmpcheck -t <IP address>
  -c : SNMP community; default is public
  -v : SNMP version (1,2); default is 1
  -w : detect write access (separate action by enumeration)

* snmpwalk
  snmpwalk -­c public ­‐v1 <IP Address>  : Enumerating  the  Entire  MIB  Tree
  snmpwalk -­c public ­‐v1 <IP Address>  <MIB Tree Number> : Enumerate particular node
  -v 1|2c|3     specifies SNMP version to use
  -c COMMUNITY      set the community string

* OneSixtyOne
  onesixtyone [options] <host> <community>
  -c <communityfile> file with community names to try
  -i <inputfile>     file with target hosts
  -o <outputfile>    output log


#### Check Point FireWall-1 Topology | Port 264

#### LDAP | Port 389

* nmap
  nmap -p 389 --script ldap-rootdse <host>            --> displays the root DSA specific entry
  nmap -p 389 --script ldap-rootdse 172.16.xx.xx

  --> Attemp LDAP searches
  nmap -p 389 --script ldap-search --script-args 'ldap.username="cn=ldaptest,cn=users,dc=cqure,dc=net",ldap.password=ldaptest,
ldap.qfilter=users,ldap.attrib=sAMAccountName' <host>
  nmap -p 389 --script ldap-search --script-args 'ldap.username="cn=ldaptest,cn=users,dc=cqure,dc=net",ldap.password=ldaptest,
  ldap.qfilter=custom,ldap.searchattrib="operatingSystem",ldap.searchvalue="Windows *Server*",ldap.attrib={operatingSystem,whencreated,OperatingSystemServicePack}' <host>


#### SMB | Port 445

* MSF
  use auxiliary/scanner/smb/smb_version
  services -p 445 -R

#### rexec | Port 512

#### rlogin | Port 513

#### RSH | port 514

#### AFP | Apple Filing Protocol | Port 548

#### Microsoft Windows RPC Services | Port 135 and Microsoft RPC Services over HTTP | Port 593
Depending on the host configuration, the RPC endpoint mapper can be accessed through TCP and UDP port 135, via SMB with a null or authenticated session (TCP 139 and 445), and as a web service listening on TCP port 593.

* MSF
  This module can be used to obtain information from the Endpoint Mapper service:
  use auxiliary/scanner/dcerpc/endpoint_mapper

  use auxiliary/scanner/dcerpc/hidden

  use auxiliary/scanner/dcerpc/management

* rpcdump (from Impacket)
  rpcdump.py 10.10.xx.xx

#### HTTPS | Port 443 and 8443

* testssl.sh


#### RTSP | Port 554 and 8554

#### Rsync | Port 873

#### Java RMI | Port 1099

* MSF
  Java RMI Server Insecure Endpoint Code Execution Scanner:
  use auxiliary/scanner/misc/java_rmi_server
  services -u -p 1099 -S Java -R

  Java RMI Server Insecure Default Configuration Java Code Execution:
  use exploit/multi/misc/java_rmi_server

* nmap
  nmap --script=rmi-vuln-classloader -p 1099 192.168.xx.xx


#### MS-SQL | Port 1433

* MSF
  queries the MSSQL instance for information:
  use auxiliary/scanner/mssql/mssql_ping
  services -p 1433 -R

  check for default passwords:
  use auxiliary/scanner/mssql/mssql_login
  set Password company@123
  services -p 1433 -R

  once you have credentials:
  use auxiliary/admin/mssql/mssql_enum
  set rhost 10.10.xx.xx
  set password company@123

  execute command using Microsoft SQL Server xp_cmdshell Command Execution:
  use auxiliary/admin/mssql/mssql_exec
  set RHOst 10.10.xx.xx
  set password company@123
  set cmd ipconfig

  domain account enumeration:
  use auxiliary/admin/mssql/mssql_enum_domain_accounts
  set rhost 10.10.xx.xx
  set password company@123

#### Oracle | Port 1521

#### ISCSI | Port 3260

#### MySQL | Port 3306

* MSF
  version enum:
  use auxiliary/scanner/mysql/mysql_version
  services -p 3306 -u -R

  MySQL Login Utility to validate login or bruteforce logins:
  use auxiliary/scanner/mysql/mysql_login
  services -p 3306 -u -R
  set username root
  set password example@123

  With known username & password:
  use auxiliary/scanner/mysql/mysql_hashdump
  creds -p 3306 -t password -u root -R
  set username root
  set password example@123

#### Postgresql | Port 5432

#### VNC | Port 5900

#### X11 | Port 6000

**** Check out that toool by SP

#### PJL | Port 9100

#### Apache Cassandra | Port 9160

#### Network Data Management Protocol (ndmp) | Port 10000

#### Memcache | Port 11211

#### MongoDB | Port 27017 and Port 27018

#### EthernetIP-TCP-UDP | Port 44818

#### UDP BACNet | Port 47808
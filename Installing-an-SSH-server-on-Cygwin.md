See http://techtorials.me/cygwin/sshd-configuration/ but, replace the second user 'sshd' by 'sshd_server' and without cyglsa-config
password for sshd_server will failed, don't proceed
then :

editrights -l -u sshd_server
editrights -a SeAssignPrimaryTokenPrivilege -u sshd_server
editrights -a SeCreateTokenPrivilege -u sshd_server
editrights -a SeTcbPrivilege -u sshd_server
editrights -a SeServiceLogonRight -u sshd_server

ssh-host-config again 
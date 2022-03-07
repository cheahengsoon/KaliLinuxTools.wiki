nmap -sS -sV -sC -p- -v -Pn 10.X.X.X -oN 10.X.X.X-SYN-results.txt

nmap -sS -sV -sC -p- -v -Pn 10.X.X.X -oN 10.X.X.X-SYN-results.txt

nmap -sS -sV -sC -p- -v -Pn 10.X.X.X -oN 10.X.X.X-SYN-results.txt

#

nmap -sV -Pn -v -p 443 --script ssl-enum-ciphers 10.X.X.X -oN 10.X.X.X-ssl-enum-ciphers-p443.txt

nmap -sV -Pn -v -p 3389 --script ssl-enum-ciphers 10.X.X.X -oN 10.X.X.X-ssl-enum-ciphers-3389.txt

nmap -sV -Pn -v -p 63150 --script ssl-enum-ciphers 10.X.X.X -oN 10.X.X.X-ssl-enum-ciphers-63150.txt

nmap -sV -Pn -v -p 636 --script ssl-enum-ciphers 10.X.X.X -oN 10.X.X.X-ssl-enum-ciphers-63150.txt

nmap -sV -Pn -v -p 3269 --script ssl-enum-ciphers 10.X.X.X -oN 10.X.X.X-ssl-enum-ciphers-3269.txt

nmap -sV -Pn -v -p 3661 --script ssl-enum-ciphers 10.X.X.X -oN 10.X.X.X-ssl-enum-ciphers-3661.txt

nmap -sV -Pn -v -p 7756 --script ssl-enum-ciphers 10.X.X.X -oN 10.X.X.X-ssl-enum-ciphers-7756.txt

#

nmap -sV -Pn -v -p 636 --script ssl-cert 10.X.X.X -oN 10.X.X.X-ssl-cert-p636.txt

nmap -sV -Pn -v -p 3389 --script ssl-cert 10.X.X.X -oN 10.X.X.X-ssl-cert-p3389.txt

nmap -sV -Pn -v -p 63150 --script ssl-cert 10.X.X.X -oN 10.X.X.X-ssl-cert-p63150.txt

nmap -sV -Pn -v -p 3661 --script ssl-cert 10.X.X.X -oN 10.X.X.X-ssl-cert-p3661.txt

nmap -sV -Pn -v -p 7756 --script ssl-cert 10.X.X.X -oN 10.X.X.X-ssl-cert-p7756.txt

#


nmap -sV -Pn -v -p 445 --script smb2-security-mode 10..X.X.X -oN 10.X.X.X-smb2-security-mode-p445.txt

nmap -sV -Pn -v -p 445 --script "smb* and not(dos or exploit)" 10.X.X.X -oN 10.X.X.X-smb-all-p445.txt

nmap -sV -Pn -v -p 445 --script smb-protocols 10.X.X.X -oN 10.X.X.X-smb-protocols-p445.txt

nmap -sV -Pn -v -p 445 --script "smb* and not(dos)" 10.X.X.X -oN 10.X.X.X-smb-noDos-p445.txt



#
nmap -sV -Pn -v -p 3389 --script rdp-enum-encryption 10.X.X.X -oN 10.X.X.X-rdp-enum-encryption-p3389.txt

nmap -sV -Pn -v -p 3389 --script rdp-enum-encryption 10.X.X.X -oN 10.X.X.X-rdp-enum-encryption-p3389.txt

nmap -sV -Pn -v -p 3389 --script rdp-ntlm-info 10.X.X.X -oN 10.X.X.X-rdp-ntlm-info-p3389.txt

nmap -sV -Pn -v -p 3389 --script rdp-ntlm-info 10.X.X.X -oN 10.X.X.X-rdp-ntlm-info-p3389.txt



#
sslyze 10.X.X.X:3389 > sslyze_10.X.X.X-3389

sslyze 10.X.X.X:3269 > sslyze_10.X.X.X-3269

sslyze 10.X.X.X:636 > sslyze_10.X.X.X-636

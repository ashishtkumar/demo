# demo
netsh interface portproxy add v4tov4 listenaddress=0.0.0.0 listenport=9999 connectaddress=172.23.150.201 connectport=9999

netsh interface portproxy show all

netstat -ano | findstr :9999

netsh interface portproxy delete v4tov4 listenaddress=0.0.0.0 listenport=9999

New-NetFirewallRule -DisplayName "Jenkins PortProxy 9999" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 9999 -Profile Any

Get-NetFirewallRule -DisplayName "Jenkins PortProxy 9999"

Remove-NetFirewallRule -DisplayName "Jenkins PortProxy 9999"
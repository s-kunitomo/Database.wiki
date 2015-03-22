1. インストール 
 `yum install -y postgres-server`
2. データベースの初期化 
`service postgresql initdb` 
3. サービスの起動 
`service postgresql start` 
4. サービスの自動起動 
`chkconfig postgresql on`
5. ポートを開く `-A RH-Firewall-1-INPUT -m state --state NEW -m tcp -p tcp --dport 5432 -j ACCEPT `
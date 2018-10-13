<VirtualHost *:80>
    DocumentRoot "D:/xampp/htdocs"
    ServerName xampp.zz
	ServerAlias www.xampp.zz
    <Directory "D:/xampp/htdocs/">
		Options Indexes FollowSymLinks
		AllowOverride all
		Order Deny,Allow
		Allow from all
	</Directory>
</VirtualHost>

<VirtualHost *:80>
    DocumentRoot "D:/xampp/htdocs/test/public"
    ServerName laratest.zz
	ServerAlias www.laratest.zz
    <Directory "D:/xampp/htdocs/test/public/">
		Options Indexes FollowSymLinks
		AllowOverride all
		Order Deny,Allow
		Allow from all
	</Directory>
</VirtualHost>
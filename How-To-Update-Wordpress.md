```
curl https://wordpress.org/latest.tar.gz >wp.tar.gz
cd /var/www/pocoproject.org/documents/blog
rm -rf wp-includes/* wp-admin/*
cp -R /home/webmaster/wordpress/wp-includes/* wp-includes/
cp -R /home/webmaster/wordpress/wp-admin/* wp-admin
cp -R /home/webmaster/wordpress/wp-content/* wp-content
cp -R /home/webmaster/wordpress/*.php .
```
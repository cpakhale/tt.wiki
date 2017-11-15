rpm -ivh chef-server-core-12.15.7-1.el6.x86_64.rpm

chef-server-ctl reconfigure

chef-server-ctl user-create admin admin strator admin@techm.com 'redhat' --filename /root/chef server/admin.pem

chef-server-ctl org-create techm 'techmahindra' --association_user admin--filename techm-validator.pem

rpm -ivh chef-manage-2.5.4-1.el6.x86_64.rpm

chef-manage-ctl reconfigure

chef-server-ctl reconfigure

check http://chef.server/



rpm -ivh chefdk-1.4.3-1.el6.x86_64.rpm 
   
12  mkdir .chef
   
13  cd .chef
   
14  cd ..
   

	download from http://chef.server/org
	knife.rb and starter kit
15  mv /root/Downloads/knife.rb /root/.chef
   
16  vi .chef/kmife.rb
   
17  vi .chef/knife.rb
   
18  mv -r chef-repo/ .chef
   
19  mv chef-repo/ .chef
   
20  mv admin.pem .chef
   
21  cd .chef
   
22  dir
   
23  knife check-ssl
   
24  knife ssl-check
   
25  knife ssl-fetch
   
26  knife ssl-check



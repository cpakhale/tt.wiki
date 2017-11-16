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



on chef client 

rpm -ivh chef-13.0.118-1.el6.x86_64.rpm 

on WS 
knife bootstrap 192.168.0.3 -x root -P Manu@123 -N client





on WS

[root@chef apache]# cat files/default/index.html 
HELLO WORLD BY CHEF

version 0.2.0





[root@chef apache]# cat recipes/default.rb 
#
# Cookbook Name:: apache
# Recipe:: default
#
# Copyright 2017, YOUR_COMPANY_NAME
#
# All rights reserved - Do Not Redistribute
#
package 'httpd' do
action :install
end

service 'httpd' do
action [:start ,:enable]
end

cookbook_file "/var/www/html/index.html" do
source "index.html"
mode "0644"
end



[root@chef apache]# knife cookbook upload apache


on ChefNode


root@chef ~]# chef-client



https://techmahindra-my.sharepoint.com/personal/tg00333354_techmahindra_com/Documents/Forms/All.aspx?slrid=6f662d9e-b04f-4000-c096-d3cb86fdb7ab&RootFolder=%2Fpersonal%2Ftg00333354_techmahindra_com%2FDocuments%2FChef&FolderCTID=0x0120008A5CB489B49CCF41B86C8299D6988C3A

















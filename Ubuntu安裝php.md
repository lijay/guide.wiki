#建立 user

sudo groupadd www
sudo useradd -s /sbin/nologin -g www www #www用户不能login
sudo mkdir -p /home/wwwroot/default/ #此路径是用于存放各域名的root路径
sudo chmod +w /home/wwwroot/default/
sudo chown -R www:www /home/wwwroot/default/



#install ppa utility
sudo apt-get update && sudo apt-get install python-software-properties

#add ppa for latest php5
sudo add-apt-repository ppa:ondrej/php5

#update first
sudo apt-get update

#install php5.5+
sudo apt-get install php5 

#確保使用的是最新版本
sudo apt-get update
sudo apt-get upgrade

sudo apt-get install php5-common php5-sqlite php5-memcached php5-gd php5-mcrypt php5-apcu php5-cli php-pear freetds-common php5-sybase php5-dev php5-curl

sudo vi /etc/php5/fpm/conf.d/20-apcu.ini

	extension=apcu.so
	apc.sh_size = 2048M

sudo vi /etc/php5/fpm/php.ini

	timezone = "Asia/Taipei"



==================================================
#install nginx (from http://wiki.nginx.org/Install)
sudo -s
nginx=stable # use nginx=development for latest development version
add-apt-repository ppa:nginx/$nginx
apt-get update 
apt-get install nginx

#stop apache2
sudo service apache2 stop

#start nginx
sudo service nginx reload

sudo vi /etc/nginx/nginx.conf
   #user nginx;    # mark掉這行
   user  www;

   #include /etc/nginx/sites-enabled/*; # mark掉這行


#新增檔案
sudo vi /etc/nginx/conf.d/default.conf

#貼上 nginx-default.conf 的檔案內容

sudo vi /etc/php5/fpm/pool.d/www.conf
#改以下幾行
	user = www
	group = www

    listen.owner = www
    listen.group = www

#==== 安裝 igbinary for memcached
#if you have libmemcached-dev < 1.0.X need to run: sudo apt-get purge libmemcached-dev
apt-get install libevent-dev
pecl install igbinary    


sudo apt-get install libcloog-ppl0 pkg-config

#cant do sudo pecl install memcached-2.1.0 cuz it wont let me use igbinary
#compiling manually per http://www.neanderthal-technology.com/2011/11/ubuntu-10-install-php-memcached-with-igbinary-support/

#install libmemcached v 1.0.X for pecl memcached 2.1.0
cd /tmp
libmemcached_ver="1.0.16"
wget https://launchpad.net/libmemcached/1.0/${libmemcached_ver}/+download/libmemcached-${libmemcached_ver}.tar.gz
tar xzvf libmemcached-${libmemcached_ver}.tar.gz
cd libmemcached-${libmemcached_ver}/
./configure

make
make install
cd ../
rm -r libmemcached-${libmemcached_ver}

#install memcached PECL extension
pecl_memcached_ver="2.2.0"
pecl download memcached-${pecl_memcached_ver}
tar xzvf memcached-${pecl_memcached_ver}.tgz
cd memcached-${pecl_memcached_ver}/
phpize
./configure --enable-memcached-igbinary
make
make install
cd ..
rm -r memcached-${pecl_memcached_ver}

#=====================================
sudo vi /etc/php5/fpm/conf.d/igbinary.ini
#加一行
   extension=igbinary.so

#== 以下因為安裝後在 /etc/php5/fpm/conf.d/ 下如果已經有 20-memcached.ini 就不需要另外增加
#sudo vi /etc/php5/fpm/conf.d/memcached.ini
#加一行
#   extension=memcached.so

#==  now restart your PHP server
sudo /etc/init.d/php5-fpm restart

#or sudo service php5-fpm restart

#==  restart nginx
sudo /etc/init.d/nginx restart

#or sudo service nginx restart


--- ext ----
#查看 ubuntu 版本
lsb_release -a 

#搜尋套件
apt-cache search php* 


#### reference ####
http://www.euperia.com/linux/install-nginx-and-php5-4-on-ubuntu-12-04/967

## memcached use igbinary 
http://stackoverflow.com/questions/6830260/how-to-enable-igbinary-with-memcached-installed-first

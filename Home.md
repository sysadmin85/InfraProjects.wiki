Puppet Manifest Examples:

============== Apache ======================

node 'host1' {
class { 'apache': }    
  apache::vhost { 'example1.com':  # define vhost resource
    port    => '80',
    docroot => '/var/www/html1'
  }
apache::vhost { 'example.com':  # define vhost resource
    port    => '80',
    docroot => '/var/www/html'
  }
apache::vhost { 'ssl.example.com':
      port    => '443',
      docroot => '/var/www/ssl',
      ssl     => true,
    }
apache::vhost { 'fourth.example.com':
      port     => '443',
      docroot  => '/var/www/fourth',
      ssl      => true,
      ssl_cert => '/etc/ssl/fourth.example.com.cert',
      ssl_key  => '/etc/ssl/fourth.example.com.key',
    }
apache::mod { 'rewrite': }
apache::mod { 'php': }
}

===================== VSFTPD ========================

# puppet module install thias-vsftpd

class { 'vsftpd':
  anonymous_enable  => 'NO',
  write_enable      => 'YES',
  ftpd_banner       => 'Marmotte FTP Server',
  chroot_local_user => 'YES',
  ascii_download_enable => 'YES',
  ascii_upload_enable   => 'YES',
   listen             => 'YES',
    tcp_wrappers       => 'YES',
    anon_upload_enable => 'YES',
}


===================== Mysql ========================
# puppet module install puppetlabs-mysql

# vi site.pp

# execute 'apt-get update'
exec { 'apt-update':                    # exec resource named 'apt-update'
  command => '/usr/bin/apt-get update'  # command this resource will run
}

# install mysql-server package
package { 'mysql-server':
  require => Exec['apt-update'],        # require 'apt-update' before installing
  ensure => installed,
}

# ensure mysql service is running
service { 'mysql':
  ensure => running,
}
------------ Create new Mysql DB -------------

class { '::mysql::server': }
mysql::db { 'database1':
  user     => 'dbuser1',
  password => 'redhat',
  host     => 'localhost',
  grant    => ['SELECT', 'UPDATE'],
}
------------------- Create new DB User --------------

Command to create hash password - mysql> SELECT PASSWORD('oka');
mysql_user { 'bob@localhost':
  ensure                   => 'present',
  max_connections_per_hour => '60',
  max_queries_per_hour     => '120',
  max_updates_per_hour     => '120',
  max_user_connections     => '10',
  password_hash            => '*F3A2A51A9B0F2BE2468926B4132313728C250DBF',
}

---------------- Set Mysql root password -----------------
class { '::mysql::server': }
$mysql_password = "redhat"
exec { "set-mysql-password":
    unless => "mysqladmin -uroot -p$mysql_password status",
    path => ["/bin", "/usr/bin"],
    command => "mysqladmin -uroot password $mysql_password",
    require => Service["mysqld"],
  }

---------------- Grant all to root -------------------
class { '::mysql::server': }
mysql_grant { 'root@localhost/*.*':
  ensure     => 'present',
  options    => ['GRANT'],
  privileges => ['ALL'],
  table      => '*.*',
  user       => 'root@localhost',
}
--- for specific DB --------
class { '::mysql::server': }
mysql_grant { 'bob@localhost/database1.*':
  ensure     => 'present',
  options    => ['GRANT'],
  privileges => ['ALL'],
  table      => 'database1.*',
  user       => 'bob@localhost',
}

------------------------ 

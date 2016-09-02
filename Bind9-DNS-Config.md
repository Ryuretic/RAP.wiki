Bind9 DNS Configuration

### /etc/bind/named.conf.options

    //Setup ACL for clients on local subnet
    acl goodclients {
        192.168.0.0/24;
        localhost;
        localnets;
    };

    options {
            directory "/var/cache/bind";
            recursion yes;
            allow-query { goodclients; };


    #        forwarders {
    #                75.75.75.75;
    #                8.8.8.8;
    #        };
    #        forward only;	
    #	 dnssec-enable yes;

            dnssec-validation auto; #auto->yes

            auth-nxdomain no;    # conform to RFC1035
            listen-on-v6 { any; };
    };

    // prime the server with knowledge of the root servers
    // https://wiki.debian.org/Bind9#Configuration
    zone "." {
        type master;
        file "/etc/bind/db.fakeroot";
    };


### /etc/bind/db.fakeroot

    @ IN SOA ns.domain.com. hostmaster.domain.com. ( 1 3h 1h 1w 1d )
     IN NS 192.168.0.1
    * IN A 192.168.0.1

<pre>
PIXELSERV-TLS(1)	    General Commands Manual	      PIXELSERV-TLS(1)



NAME
       pixelserv-tls  -  a  tiny bespoke HTTP/1.1 webserver with HTTPS support
       for blocking and logging adverts requests

SYNOPSIS
       pixelserv-tls [ip_addr | hostname] [-2] [-f] [-k HTTPS_PORT]  [-l]  [-l
       LEVEL]	[-n   IFACE]   [-o  SELECT_TIMEOUT]  [-O  KEEPALIVE_TIME]  [-p
       HTTP_PORT] [-R] [-s STATS_HTML_URL] [-t STATS_TXT_URL] [-T MAX_THREADS]
       [-u USER] [-z PATH_CERTS]


DESCRIPTION
       pixelserv-tls  is  a tiny bespoke HTTP/1.1 webserver with HTTPS support
       that acts  on  behalf  of  hundreds  of	thousands  of  adverts/tracker
       servers.   It  responds to all requests with nothing and can be config-
       ured to capture what ad networks and trackers intend to send them about
       you.

       pixelserv-tls  supports	TLS1.2	for  HTTPS.   Server  certificates for
       domains are automatically generated on demand and on the first request.
       It  can output access log and HTTP POST contents to syslog.  pixelserv-
       tls is a useful tool to	inspect  and  whitelist  domains  aggressively
       adblocked and giving trouble in loading a webpage.

       Best of of all pixelserv-tls accelerates web browsing!

OPTIONS
       ip_addr, hostname
	      Specify  an  IP  address pixelserv-tls shall listen on. Hostname
	      can be used in place of IP  address.   If  omitted  and  no  '-n
	      IFACE' specified, pixelserv-tls will listen on 0.0.0.0.

       -2     Disable  HTTP  204 response to '/generate_204' requests.	In the
	      event that Chrome detects network issues that might be caused by
	      a  captive  portal,  Chrome  will  make  a cookieless request to
	      http://www.gstatic.com/generate_204 and check the response code.
	      If  that	request  is  redirected, Chrome will open the redirect
	      target in a new tab on the assumption that it's a login page.

       -f     Stay in foreground. Do not daemonize the process.

       -k HTTPS_PORT
	      Specify a port pixelserv-tls  shall  accept  HTTPS  connections.
	      This  option  can be set multiple times to specify more than one
	      port.  If omitted, default is 443.

       -l     For backward compatibility. Equivalent to '-l 4'.

       -l LEVEL
	      Set log level. Messages will be output to syslog.  pixelserv-tls
	      has six tiers of logging with increasing verbosity. 0 - critical
	      1 -error 2 - warning 3 - notice 4 - info 5 debug. To log request
	      URLs  and  POST  contents, set level to 4 or higher. If omitted,
	      default is set to 1.

       -n IFACE
	      The network interface pixelserv-tls shall listen on. If  omitted
	      and  no ip_addr or hostname specified, pixelserv-tls will listen
	      on all interfaces.

       -o SELECT_TIMEOUT
	      Specify the amount  of  time  in	seconds  select()  and	recv()
	      syscalls	used  in  pixelserv-tls  shall	wait  for  data. After
	      SELECT_TIMEOUT seconds and still no  data  from  network,  these
	      syscalls will return. Default is 1 second.

       -O KEEPALIVE_TIME
	      Set  the	minimum amount of time in seconds that a HTTP/1.1 per-
	      sistent connection shall be kept alive. The connection  will  be
	      closed  if client side shuts down or this amount of time expires
	      without receiving any request.

       -p HTTP_PORT
	      Specify a port pixelserv-tls shall accept HTTP connections. This
	      option  can be set multiple times to specify more than one port.
	      If omitted, default is 80.

       -s STATS_HTML_URL
	      Customize the path where pixelserv-tls shall  respond  with  the
	      HTML  verson  of	server statistics page. If omitted, default is
	      '/servstats'.

       -t STATS_TXT_URL
	      Customize the path where pixelserv-tls shall  respond  with  the
	      plain text verson of server statistics page. If omitted, default
	      is '/servstats.txt'.

       -T MAX_THREADS
	      Set the limit on maximum	number	of  concurrent	threads.  pix-
	      elserv-tls  currently handles one HTTP/1.1 persistent connection
	      in each thread. This limit will prevent overloading  the	system
	      if  pixelserv-tls  happens to be serving many clients.  If omit-
	      ted, default is 1200. Default is more than enough for  all  SOHO
	      environemnts.

       -u USER
	      Set  the	user  account  pixelserv-tls  shall use after dropping
	      root. Default is 'nobody'.

       -z DIR_CERTS
	      pixelserv-tls will read the CA certificate (ca.crt) and its pri-
	      vate  key (ca.key) from this directory on startup. Automatically
	      generated certificates will also be saved to this directory.  If
	      omitted, default is '/opt/var/cache/pixelserv'.

	      DIR_CERTS  shall	have  read/write  permission  for  'nobody' or
	      'USER' if '-u USER' is set.



							      PIXELSERV-TLS(1)
</pre>
Welcome to the aiot-nottingham wiki!
Step 1.

To set up a tunneled SSH connection to a MySQL server at remotehost.com:

    ssh -fNg -L 3307:127.0.0.1:3306 myuser@remotehost.com

If using Public Key Authentication, add (-i) switch to above:

    -i /path/to/public/key

Step 2.

Now tell the local MySQL client to connect to localhost port 3307 (which is forwarded via ssh to remotehost.com:3306) over your SSH tunnel setup in Step 1.

    mysql -h 127.0.0.1 -P 3307 -u dbuser -p db

The exchange of data between client and server is now sent over the encrypted ssh connection.

Step 3.

Now connect up your PHP application with:

    <?php
          $smysql = mysql_connect( "127.0.0.1:3307", "dbuser", "PASS" );
          mysql_select_db( "db", $smysql ); 
    m?>

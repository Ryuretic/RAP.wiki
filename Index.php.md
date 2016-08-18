This file has to be saved to the following file: /var/www/index.php.

May need to create the file first: 
$ touch index.php
    
    <header>
    <title> Trusted Agent </title>
    </header> 
    <body>
    <!--
    type="hidden" target="_myFrame" name="myForm" 
    -->
    
     <form method="POST" id="myForm" action="cgi-bin/process_data.py" >
        <p>
            <input name="localIP" id="hostIP" value="test" /><br>
            <input name="remoteIP" id="REMOTE_ADDR" value="test" />
            <input type="submit" value="Submit">
        </p>
    </form>
    <!--    
    <p> Remote Address: <text id="REMOTE_ADDR"> </text></p>
    -->
    <script>
    //javascript using WebRTC to detect local IP    
    var findIP = new Promise(r=>{var w=window,a=new (w.RTCPeerConnection||w.mozRTCPeerConnection||w.webkitRTCPeerConnection)({iceServers:[]}),b=()=>{};a.createDataChannel("");a.createOffer(c=>a.setLocalDescription(c,b,b),b);a.onicecandidate=c=>{try{c.candidate.candidate.match(/([0-9]{1,3}(\.[0-9]{1,3}){3}|[a-f0-9]{1,4}(:[a-f0-9]{1,4}){7})/g).forEach(r)}catch(e){}}})
    
    findIP.then(ip => document.getElementById('hostIP').value = '('+ip+')').catch(e => console.error(e))
    
    </script>   
    
    <?php 
        $mac_string = shell_exec("arp -a");
        $mac_array = explode(" ",$mac_string);
        $mac = $mac_array[3];
        echo "<br>";
    //    for ($x=0; $x <= 10; $x++){
    //        echo "<br>";
    //        echo $x,", ", $mac_array[$x]; }
    //echo "<br>";
    //echo $mac_array[3];
    ?>
        
    <script type="text/javascript">
        //var ip = "<?php echo $_SERVER['SERVER_ADDR']; ?>";
        //var ip = location.host;
        //var ip = HTTP_X_FORWARDED_FOR;
        var ip = "<?php echo $mac_array[1]; ?>";
        //var ip = https://l2.io/ip
        document.getElementById('REMOTE_ADDR').value = ip; 
    </script>
    
    
    <script>
    var auto_refresh = setInterval(function() { submitform(); }, 1000);
    function submitform()
    {
      //alert('test');
      document.getElementById("myForm").submit();
    }
    </script>
    
    </body>
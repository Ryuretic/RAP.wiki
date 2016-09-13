Place this file in the following location: /var/www/cgi-bin/    
Modify the files permissions: $ sudo chmod 705 passkey.py

	#####################################################################
	# Ryuretic: A Modular Framework for RYU                             #
	# !/var/www/cgi-bin/passkey.py                                      #
	# Author:                                                           #
	#   Jacob Cox (jcox70@gatech.edu)                                   #	  
	# process_data.py                                                   #
	# date 12 May 2016                                                  #
	#####################################################################
	# Copyright (C) 2016 Jacob Cox - All Rights Reserved		    #
	# You may use, distribute and modify this code under the	    #
	# terms of the Ryuretic license, provided this work is cited	    #
	# in the work for which it is used.				    #
	# For latest updates, please visit:				    #
	#	      https://github.com/Ryuretic/RAP	                    #
	#####################################################################
	# This script takes data obtained from /var/www/index.php (mac and  #
	# passkey) and calls the ClientTable_Handler.py to querry the	   #
	# /var/www/cgi-bin/ClientTable.txt file. If there is a mac and	  #
	# passkey match, then the user is notified that privileges are be-  #
	# ing restored.													 #
	#####################################################################

	#!/usr/bin/env python 

	import cgi
	import cgitb
	import sys
	sys.path.insert(0,'/home/ubuntu/mininet-wifi/Ryuretic')
	from ClientTable_Handler import ClientTable_Handler

	cgitb.enable()

	def htmlTop():
		print("""Content-type:text/html\n\n
		<!DOCTYPE html>
	<html lang="en">
	<head>
	<meta charset="utf-8"/>
		<title> Trusted Agent </title>
	</head>
	<body>
		 """)

	def htmlTail():
		print("""</body>
				</html>""")

	def getData():
		formData = cgi.FieldStorage()
		mac = formData.getvalue('mac')
		passkey = formData.getvalue('passkey')
		#print "New Data going in page"
		#print "{0}, {1}".format(mac,passkey)
		return mac, passkey

	def displayForm2(mac):
		print ("""Your MAC is :{0} <br>
		<form method="POST" id="myForm" action="passkey.py" >
		<input type="hidden" name="mac" value={0} >
		<br>
		<input type="text" name="passkey" required="required">
		<br><br>
		<input type="submit" value="Submit PassKey" >
		</form>""").format(mac)



	#main program
	if __name__ == "__main__":
		try:
			htmlTop()
			mac, passkey = getData()
			c_handle = ClientTable_Handler()
			found,keyID = c_handle.validate_passkey(mac, passkey)
			##Retrieve host information
			##need the keyID to be returned
			if found == True:
				print "<h2> Revocating Deny Policy </h2>"
				print "<b> (Please try again in 1 minute.)</b>"
				c_handle.send_revocation(keyID)
			else:
				print ("<h2>That is incorrect </h2>")
				print ("<br>")
				print "You entered {0} <br>".format(passkey)
				print ("<h3> Please try again </h3>")
				displayForm2(mac)
				

			##print ("Your passkey is {0}".format(str(found)))
			#print "<br>"
			#print("You entered passkey: {0}".format(passkey))
			#print "<br>"
			#print("Your MAC is: {0}".format(mac))
			

			htmlTail()
		except:
			cgi.print_exception()

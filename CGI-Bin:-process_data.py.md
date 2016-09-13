Copy the following to /var/www/cgi-bin/process_data.py. 

	#####################################################################
	# Ryuretic: A Modular Framework for RYU                             #
	# !/var/www/cgi-bin/process_data.py                                 #
	# Author:                                                           #
	#   Jacob Cox (jcox70@gatech.edu)                                   #      
	# process_data.py                                                   #
	# date 12 May 2016                                                  #
	#####################################################################
	# Copyright (C) 2016 Jacob Cox - All Rights Reserved            	#
	# You may use, distribute and modify this code under the            #
	# terms of the Ryuretic license, provided this work is cited        #
	# in the work for which it is used.                                 #
	# For latest updates, please visit:                                 #
	#                    https://github.com/Ryuretic/RAP                #
	#####################################################################
	# This script takes data obtained from /var/www/index.php (mac and  #
	# passkey) and calls the ClientTable_Handler.py to querry the       #
	# /var/www/cgi-bin/ClientTable.txt file. If there is a mac and      #
	# passkey match, then the user is notified that privileges are be-  #
	# ing restored.                                                     #
	#####################################################################

	#!/usr/bin/env python 

	import cgi
	import cgitb
	import sys
	import subprocess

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
		localIP = formData.getvalue('localIP')
		remoteAddr = formData.getvalue('remoteIP')
		mac = formData.getvalue('remoteMac')
		match = 'P' if localIP == remoteAddr else 'F'
		return mac, localIP, remoteAddr, match

	def displayForm2(mac):
		print ("""Your MAC is :{0} <br>
		<form method="POST" id="myForm" action="passkey.py" >
		<input type="hidden" name="mac" value={0} >
		<br>
		<input type="text" name="passkey" required="required">
		<br><br>
		<input type="submit" value="Submit PassKey" >
		</form>""").format(mac)

	#def displayForm(mac):
		#print ("Your MAC is :{0}".format(mac))
		#print ("<form method='POST' id='myForm' action='passkey.py' >")
		#print ("<input type='hidden' name='mac' value={0} >".format(mac))
		#print ("<br>")
		#print ("<input type='text' name='passkey' required='required'>")
		#print ("<br> <br>")
		#print ("<input type='submit' value='Submit PassKey' >")
		#print ("</form>")
		
	#def displayContent():
		#script_path = "/var/www/cgi-bin/passkey.php"
		#content = open(script_path).readlines()
		##content = subprocess.Popen(['php',script_path], stdout=subprocess.PIPE))
		##result = content.communicate()[0]
		##print result
		#for line in range(len(content)):
			#content_line = content[line].rstrip(' \n\r\0')
			#print ('{0}'.format(content_line))

	#main program
	if __name__ == "__main__":
		try:
			htmlTop()
			mac, localIP, remoteAddr, match = getData()
			c_handle = ClientTable_Handler()
			#Retrieve host information
			stat, keyID, valid = c_handle.get_client_data(mac)
			if valid == True and stat == 'test':
				c_handle.load_ip_match(keyID,match)
				print ("Data retrieved: stat->{0}; keyID->{1}; valid->{2}".format(stat,keyID,valid))
				print "<br>"
				#Modify this code to display a new page for the user.
				print("Your MAC: {0}".format(mac))
				print "<br>"
				print("Your local IP: {0}".format(localIP))
				print "<br>"
				print("Your remote IP: {0}".format(remoteAddr))
				print "<br>"
				print("Match is : {0}".format(match))
			elif valid == True and stat == 'deny':
				print ("<h2> MAC Addressed Blocked </h2> <br>")
				try:
					displayForm2(mac)
				except:
					print "Content Not Diplayable"
			else:
				print ("<h2> Nothing here for you! </h2>")
			   
			#Load match results into RapTable.txt
			#c_handle.load_ip_match('101',match)
			

			htmlTail()
		except:
			cgi.print_exception()


The following code should be modified to ignore (by port, by MAC, etc.) any traffic arriving from our subnet's legitimate NAT.

### TTL Check: 
 
    def TTL_Check(self, pkt):    
        print "TTL Check called"    
        fields, ops = self.default_Field_Ops(pkt)    
       # print "\n*******pkt_in_handler - TTL_Check********"    
        if pkt['ttl'] == 63 or pkt['ttl'] == 127:    
            print "XxXxXx  NAT Detected  xXxXxX"    
            #drop all packets from port with TTL decrement    
            fields['keys'] = ['inport']    
            fields['inport'] = pkt['inport']    
            ops['priority'] = 100    
            ops['op']='drop'    
        return fields, ops    

### Display TCP Fields

    def displayTCPFields(self,pkt):    
        a = pkt['bits']    
        #if a != 16 and a != 17 and a != 24:    
        if a not in [16,17,24]:    
            print "*******************\n", a, '\n ', a,"\n*******************"    
        print 'SEQ:', pkt['seq'], '\tACK:', pkt['ack'], \    
          '\tSport:', pkt['srcport'], '\tDport:', pkt['dstport'], \    
          '\tt_in:', pkt['t_in'], '\tFlags:', pkt['bits']    
        
        if pkt['srcport'] == 80:    
            distTuple = (pkt['srcip'],pkt['srcport'])    
            locTuple = (pkt['dstip'],pkt['dstport'])    
        else:    
            locTuple = (pkt['srcip'],pkt['srcport'])    
            disTuple = (pkt['dstip'],pkt['dstport'])    
        
        keyFound = self.tta.has_key(locTuple)    
        
        if keyFound and pkt['srcport'] != 80:        
            if self.tta[locTuple]['check'] == False:    
                ack = self.tta[locTuple]['ack']    
                t_old = self.tta[locTuple]['t_in']    
                if pkt['seq'] == ack:    
                    print '******************\n',pkt['t_in'], ' - ', t_old    
                    time2ack= pkt['t_in'] - t_old    
                    self.tta[locTuple]['check'] = True    
                    if self.ttaAv == 0:    
                        self.ttaAv = time2ack    
                    else:    
                        self.ttaAv = (self.ttaAv + time2ack)/2    
                    print 'TTA: ', time2ack, '\tTTA Av: ', \    
                          self.ttaAv, '\n************'    
        elif pkt['srcport'] == 80:    
            if keyFound != True:    
                self.tta[locTuple] = {'ack':pkt['ack'], 't_in':pkt['t_in'],\    
                                  'check':False, 'cnt':1}   
            elif keyFound == True:    
                count = self.tta[locTuple]['cnt']    
                #print '*********Count: ', count    
                if self.tta[locTuple]['check'] == True:    
                    self.tta[locTuple] = {'ack':pkt['ack'], 't_in':pkt['t_in'],\    
                                          'check':False, 'cnt':1}    
                elif self.tta[locTuple]['check'] == False and count >= 1:    
                    self.tta[locTuple]['cnt'] = count + 1    
                    self.tta[locTuple]['t_in'] = pkt['t_in']    
            else:    
                print pkt['tcp']    



                
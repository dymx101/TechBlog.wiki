##iOS端使用XMPPFramework和tigase进行通信，基本过程如下:

###1. 创建XMPPStream对象，此对象负责维护Socket连接及消息收发:        
    _xmppStream = [[XMPPStream alloc] init];        

###2. 设置HostName,HostPort:        
    [self.xmppStream setHostName:kXMPP_HOST];        
    [self.xmppStream setHostPort:kXMPP_PORT];        

###3.设置自动重连        
    _xmppReconnect = [[XMPPReconnect alloc] init];        
    [_xmppReconnect activate:self.xmppStream];        
    [_xmppReconnect setAutoReconnect:YES];        

###4. 设置JID进行连接        
    [self.xmppStream setMyJID:JID];        
    [self.xmppStream connectWithTimeout:XMPPStreamTimeoutNone error:nil];        

###5. 验证用户名密码        
    [self.xmppStream authenticateWithPassword:self.myPassword error:nil];        

###6. 上线        
    XMPPPresence *presence = [XMPPPresence presence];        
    [self.xmppStream sendElement:presence];        

###7. 收消息        
    - (void)xmppStream:(XMPPStream *)sender didReceiveMessage:(XMPPMessage *)message;        

###8. 发消息        
    XMPPMessage *message = [XMPPMessage messageWithType:@"chat" to:self.chatJID];        
    [message addBody:_chatTextField.text];        
    [[JKXMPPTool sharedInstance].xmppStream sendElement:message];        

###9. 下线        
    XMPPPresence *presence = [XMPPPresence presenceWithType:@"unavailable"];        
    [[self xmppStream] sendElement:presence];        

###10. 关闭连接        
    [_xmppStream disconnect];        
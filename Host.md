# Host a game in multiplayer
_This page is under construction I will add more content later_

## Host and clients
If you want play MMVS in multiplayer you need an host and clients.  
The host will host a server and the clients will join the server.  
It is preferable that the host is the one with the best internet connection.  
![HostClient](https://user-images.githubusercontent.com/7216958/159592759-a965c658-3b02-4f49-a435-e5af02e53cc8.jpg)

## Port forward for host
For host a server the host should the open ports 7777 or do a redirect to the ports 7777 in the configurations of your home router.  
I'll show you how I do that on my side with a "BBox" router (Bouygues), but the operation is similar for you.

### Found your local IP and Router IP.
First you need know your local IP. That the address of the computer where you host the server.
For windows: 
- Press Windows key + R
- Type the command `cmd` and press the Enter key. 
- Command Prompt is now Open, Type the command `ipconfig` and press the Enter key.  
![LocalIP](https://user-images.githubusercontent.com/7216958/159598498-a0b61efb-453b-47f7-905b-4a60cbbce7e2.jpg)
- The line IPv4 Address contain your Local ip address. **Note it for later.**
- The line Default Gatway is your Router ip address. **Note it too.**

### Connect to your Home Router and configure port forward.
To connect to your router just need enter the Router ip address in the web adress.
![Router page](https://user-images.githubusercontent.com/7216958/159599544-8543c631-9144-4120-b4f0-3c943c26d6fb.jpg)

Open the section port forward.  
![port forward](https://user-images.githubusercontent.com/7216958/159594630-3ba5ab1f-8f7f-4cf1-82d7-ba3ac9628f17.jpg)

Now in port forward configuration I will add a new rule for redirect the port 7777 to the port 7777 for my local IP. (Protocol TCP and UDP)
![Game ports](https://user-images.githubusercontent.com/7216958/159600913-90063907-5bf0-4c56-858b-41800fd6a4ef.jpg)

**Protocol**: You need use TCP and UDP. If you can't use the both you need do two rules, One with TCP and one with UDP)  
**Local IP**: use your local IP. As I say local IP is the address of the computer where you host the server.  
**External port**: Use 7777. If 7777 is already used or don't work you can use another port, exemple 8888. But you need note it.
**Internal port**: Use 7777. That the game port and you can't change it for the moment.

Ok that done! Now you need restart your home router for apply the changes.
Now that you open the ports 7777 you can host a server!

## Host a server
For host a server you just nee start the game with several players.  
<img src="https://user-images.githubusercontent.com/7216958/155290921-186fc3dd-80ca-4d0a-8d32-5ceb26690436.png" width="50%" height="50%">

You can also host an dedicated server. _Note: This don't work for the moment, wait the next version._
This is useful to let the server run without having the full game running in the background. and it is possible to join your own server 
For this you need open the file "MacroMicroVRServiceServer.exe" with comande line.

```
MacroMicroVRServiceServer.exe -log -unattended
```

## Join an server
Port 7777 open and server launch? Now you can let your friends join your server!
For this you need share your public IP with the external port. But warning share it with people you trust.
For know your public adress ip check here: https://www.bleuraven.fr/ipv4/

Now your friend can join you with your address ip and the external port.  
like here -> [IP]:[ExternalPort] == 89.00.000.202.7777  
![Join](https://user-images.githubusercontent.com/7216958/159604399-161df4c5-0d2a-4624-bb3b-c15665f0e1fd.jpg)  
Warning: the host and clients need use the same version!

If that don't work you can try another external port in the router configuration but don't forget to restart the router for apply the change.  
If that work: have fun! :D  
![BobAndLenon](https://user-images.githubusercontent.com/7216958/159607279-443ee34f-59bf-4166-b06f-acab6cc5b348.jpg)

## Vlan Join/Host (Not recommend)

You can also use a Virtual Private Network (VPN) or VLAN like Hamachi, Radmin_VPN, Tunngle or Evolve. Example (https://www.youtube.com/watch?v=nQfPh4GXMu8).

### **Install Java 17**

     Select the appropriate download for your system.
https://bell-sw.com/pages/downloads/

### **Download Minecraft Server .jar**

https://www.minecraft.net/en-us/download/server

Direct Link:

https://piston-data.mojang.com/v1/objects/84194a2f286ef7c14ed7ce0090dba59902951553/server.jar

Run it with this(Linux ONLY):

     java -Xmx2g-Xmx2g-jar minecraft_server.1.20.1.jar nogui 

Please note that to allocate more ram, you adjust the values between `java` and `-jar`. `-Xmx` defines how much memory it is allowed to use. `-Xmx2G `(2 gigabytes) is more than enough for a home server with 5 players on default [simulation distance](https://minecraft.fandom.com/wiki/Simulation_distance) (5×212 = 2205 chunks simulated), but do scale it up by your actual settings. Setting the value too low causes frequent GC stops. Making it too high can make GC too long on Java 8 – a version you should not be using in the first place.

Delete the `nogui` if you want to run it with a gui. Some have reported much better performance with the gui disabled.

**Minecraft options**

Options for the server JAR go after the -jar minecraft_server.jar part. Run with `--help` to see all available arguments that can be passed to the server.

**Port Forwarding:**

For Linux: 

`nc unix.system.ip.here 25565 `

For Windows and MacOS Firewall Managment:
https://www.hostinger.com/tutorials/how-to-port-forward-a-minecraft-server

You also have to set up port forwarding on your router settings. Instructions vary by router. While you are setting that up, you should also set up a static IP address so that people can join your server easily without having to reset it every time.

At this point you should have a fully functioning server.


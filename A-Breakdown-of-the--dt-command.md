Hello! This page will explain exactly what happens when you type in `/dt d Hi` on Kronosville and hit enter. Let's get started.

First, your Minecraft client sends the request `/dt d Hi` to the HostHorde server in Virginia. Over in Virginia,
Bukkit registers that as a command and passes it to the `OneB` plugin's executor. The executor then passes the data to the `Dovahzul.translate(String, String)` method. `Dovahzul.translate(String, String)` then sends a request to the `thuum.org` server. PHP on `thuum.org` then translates the message and sends it back to the `Dovahzul.translate(String, String)` method, which proceeds to send it back to the executor. The executor tells Bukkit to display to you the translated message. And that's it.

Tune in next time to hear about `/dc`.
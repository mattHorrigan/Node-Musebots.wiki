Hello!

You are probably interested in the Node Musebots because you want a way of connecting multiple different music-making applications over UDP so they can communicate with each other in performance.

Node Musebots provides a cross-platform solution with relatively few dependencies.  It requires [**Node.js**](https://nodejs.org/en/), so install that to begin with.  Ideationally, Node Musebots stem from the [Musebot Framework](https://github.com/musebots/Musebots), originally designed to facilitate musical metacreation.  However, we can apply the networking ideas behind the musebot framework to many inter-computer improvisation and live-creation situations.

**Node Musebots** has two components:
1. a network facilitation program called `MusebotNetworkManager.js` that manages port assignments (available here packaged with its dependencies as `MusebotsConductorNode.zip`; and
2. a template that you drop into your programs which communicates with the network facilitation program (available here packaged with its dependencies as `MusebotCommunicatorModule.zip`.  The template can be implemented in various languages as long as it meets a certain specification.  The template I have provided to begin with is in Max/MSP, at the file `template.maxpat`.  **This template also works the same way in Max for Live devices as it does in regular Max/MSP.**

If you are running on Mac OS, the `run.command` file will work to start up `MusebotNetworkManager.js`.  If you are using a different operating system, you will need to start `node` and get it running the `MusebotNetworkManager.js` file however you usually do in your environment.

Once that happens, any program that includes `template.maxpat` - i.e **Musebots** - will find node at TCP port `8888` and request a port assignment to listen to.  Musebots can then broadcast messages to all other active musebots.  `MusebotNetworkManager.js` insures that any two Musebots don't try to bind to the same port.  When a musebot shuts down, `MusebotNetworkManager.js` makes its port available to others.
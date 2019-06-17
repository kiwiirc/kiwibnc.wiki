We're currently working on this bouncer, as well as writing some close integrations for it with KiwiIRC. While there's still a lot to do to get both projects working better together and more consistently, you can try it out today and give us feedback if you don't mind the possibility of some broken software :)

First off, setting up [KiwiBNC](https://github.com/kiwiirc/kiwibnc):

1. Install [RabbitMQ](https://www.rabbitmq.com/download.html) using the instructions in the sidebar of the download page.
2. Start RabbitMQ using something like `rabbitmq-server`
3. Clone or get [KiwiBNC](https://github.com/kiwiirc/kiwibnc) in its own folder.
4. Install the dependencies with `npm install`
5. Modify the bnc's `config.ini`, specifically the `listener`, e.g. `0.0.0.0:3001`
6. Run `node src/server.js adduser` to add your username to the bouncer.
7. Run `node src/server.js` to start and run the bouncer – you should see it start the sockets and the worker components.

Now, to setup [webircgateway](https://github.com/kiwiirc/webircgateway):

1. Download and run using the [instructions in webircgateway's repo](https://github.com/kiwiirc/webircgateway#building-and-development).
2. Configure the `bind` and `port` details of `server.1` – this is what webircgateway will listen on, e.g. `0.0.0.0` / `3002`
3. Run webircgateway with that config file.

Now, to setup [KiwiIRC](https://github.com/kiwiirc/kiwiirc):

1. Follow the standard install instructions [listed here](https://github.com/kiwiirc/kiwiirc/#dependencies) (you'll want to build from source as the bouncer support is getting improved daily).
2. Make `kiwiServer` point towards your local webircgateway, e.g. `"kiwiServer": "http://127.0.0.1:3002/webirc/kiwiirc/",`
3. Make `startupOptions.server` and `.port` point towards your bouncer details, e.g. `"server": "localhost", "port": 3001,`
4. Set `startupOptions.nick` and `.password` to your bouncer username and password, e.g. `"nick": "dan", "password": "password",`
5. Set `startupOptions.allowNoChannel` to `true` and `startupOptions.remember_buffers` to `false`, e.g. `"allowNoChannel": true, "remember_buffers": false,`
6. Set `startupOptions.bouncer` to `true`, e.g. `"bouncer": true,`
7. Run KiwiIRC, visit the page and then click **Start**!
8. You should now be using the bouncer – webircgateway should be dumping some status messages if you have the logging configured

--------

Hopefully this should get you running! Keep in mind that right now there are bugs, there are things we haven't polished, and KiwiBNC is currently being developed, so your mileage may vary in terms of stability and such ;)

I've got my config setup here, which should give more context to the config changes listed above: https://gist.github.com/DanielOaks/7787712f68f9bfe60f633ac50f6c4033

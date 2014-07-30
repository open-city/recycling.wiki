## Detailed Mac dev setup instructions

These instructions are a more detailed version of what you'll find the project [README][6]
### Installing Node

The simplest way is with one of Node's provided [downloadable installation packages][1]. If you're stout of heart and think you'll be developing and/or contributing to other node applications in the future, you might consider [installing Node using NVM][2], which allows you to run multiple versions of Node side by side. (that page also assumes you're on a mac or linux machine).

### Installing Postgres

The easiest way to do this is probably using [Homebrew][3]. This again assumes you're using a Mac. If you're not, there may be someone else who can chime in with Windows instructions. To install homebrew, scroll all the way to the bottom of that page to where it says "Install Homebrew" and paste that line into a terminal window. Once homebrew is installed, type into the terminal:

    brew update && brew install postgresql

You should see a bunch of text fly by, then at the end you'll see a few headings:

   - Create/Upgrade a database: run the "initdb" command listed there.
   - Start/Stop PostgreSQL: If you want postgres to start up every time you
     start your computer, follow the instructions there for doing so. Otherwise,
     make note of the commands to start and stop manually.

These instructions are adapted from [this tutorial][4], which has a bunch of stuff you don't need, but might shed further light if you run into trouble.

### Dev Setup

Assuming you've gotten this far with no trouble, you can now follow the steps in the README under "Getting Started". CD into the application directory and type `npm install`. Again, you'll see a bunch of text fly by while all of your project-specific dependencies are installed (they're defined in the file package.json, if you're curious)

Once that's done, follow the next set of instructions for setting up your database. Type or paste each of those commands in one by one. Note that `postgres=#` is a prompt, so you don't type that in.

In the second to last step, when you copy the environment variables file, you'll need to generate a mapquest application key at http://developer.mapquest.com. Once you've done that, the key into envvars.js where it says "YOUR_APPLICATION_KEY_HERE". Make sure you're pasting that into envvars.js, NOT envvars.js.sample.

After that, type `node server.js` from the project root. If all goes well, the last line on the terminal should say `Express server listening on port 3000`. Once you see that, you can view the app by going to [http://localhost:3000][5] in your browser.

[1]: http://nodejs.org/download/
[2]: https://www.digitalocean.com/community/tutorials/how-to-install-node-js-with-nvm-node-version-manager-on-a-vps#installation
[3]: http://brew.sh
[4]: http://www.moncefbelyamani.com/how-to-install-postgresql-on-a-mac-with-homebrew-and-lunchy/
[5]: http://localhost:3000
[6]: https://github.com/open-city/recycling/#requirements
* [Docker Machine](https://docs.docker.com/machine/) and [binaries](https://docker-machine-builds.evanhazlett.com/latest/)

  Docker machine for windows using Hyper-V: `docker-machine create -d hyper-v vmname`

* [Docker Toolbox](https://www.docker.com/docker-toolbox)

* [Docker tutorial](http://prakhar.me/docker-curriculum/)

* [http://rancher.com/](Rancher private clound and RancherOS for docker hosts)

* [[Server monitoring]]

* [[ansible]]

* [Chef Solo Tutorial](http://www.opinionatedprogrammer.com/2011/06/chef-solo-tutorial-managing-a-single-server-with-chef/)

* Sending Telegram notifications

    URL="https://api.telegram.org/bot$TELEGRAM_KEY/sendMessage"
    curl -s -d "chat_id=$CHAT_ID&disable_web_page_preview=1&text=$1" $URL > /dev/null

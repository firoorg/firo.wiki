Zcoin cloud mining guide for newbies
==============================

*Copyright 2017 by Zcoin developers*

**Part 1 - Google Cloud**


1 - First is of course to register if you don't have any. Simply go to https://console.cloud.google.com/ and follow the instruction.

After activating your account and give Google the information they require, you should be able to use their services.

Go to https://console.cloud.google.com/billing to check your current billing account. You should see your free trial credit (300$) in the standard billing.

![1](https://s24.postimg.org/8r1jvuwtx/image.png)

**Remember that you can't use this free trial credit to mine cryptocurrencies because it's against Google' ToS and they will suspend your account if you use that billing to mine. **

2 - Therefore, we have to create another billing account. Simply click on 'New billing account'. 
![2](https://s24.postimg.org/oo0bskp85/image.png)
Give it a name, then click Continue. 
![3](https://s24.postimg.org/tzjtr10ol/image.png)
Choose the country, click Confirm.
![4](https://s24.postimg.org/5hn4pe8qd/image.png)
You have to give your info and the payment data, then click Submit and enable billing.
![5](https://s24.postimg.org/n6evh0khh/image.png)
You should be able to use the new billing account to mine now.

If you have some credits you could redeem them at https://console.cloud.google.com/billing/redeem
![6](https://s24.postimg.org/wfln4vir9/image.png)
Make sure you choose the right billing account.

That is for the billing part. You could create as many billing accounts as you want with Google Cloud, which is a nice thing.

3 - Now comes to the mining part. You just go back to your home page at google cloud and create a new project. Simply click on the text near the Google Cloud Platform banner on top left side and click on *Create project*. 
![7](https://s24.postimg.org/l0kkmih11/image.png)
Give it a name and click on *Create*. It will take a few minutes.
![8](https://s23.postimg.org/plke1y6q3/image.png)

**To ensure you choose the right billing you might want to check your billing page again to see whether the new project is linked correctly to your new billing account.**

4 - Make sure you choose the newly created project, then click on top left icon and choose Compute Engine.
![9](https://s24.postimg.org/5f7ugaugl/image.png)

If the screen shows like this then you do correctly, it will take another few minutes to activate the compute engine.
![10](https://s24.postimg.org/4bnq4c9th/image.png)
Then choose Instance templates and click on Create instance templates. 
Choose customize and set the specs like below: 8 cores, 7.2 GB RAM, Ubuntu 14.04 LTS, then click on **Management, disk, networking, SSH keys**
![11](https://s24.postimg.org/511x2ykz9/image.png)

**Remember to choose Preemptibility = On to reduce the cost and you have to use the startup script as described below**

Startup script basically does all the dirty mining work for you at start so you really should to use them, esp. when you set the instance with *Preemptibility = On*. 

You have two choices of startup script:
**Remember to change the pool info to your need.**

a) Update the instance and compile cpuminer from source, which should take about 10-20minutes. Advantage: you don't have to trust our precompiled-binaries.
Just paste this code on the startup script field at google cloud.


    #!/bin/bash
    sudo apt-get update
    sudo apt-get install -y build-essential libssl-dev libcurl4-openssl-dev libjansson-dev libgmp-dev automake git screen
    git clone https://github.com/Optiminer/cpuminer-xzc
    cd cpuminer-xzc
    ./build.sh
    cp cpuminer ../
    cd ..
    screen -d -m ./cpuminer -a lyra2rev2 -o stratum+tcp://xzc.pool.mn:2428 -u yourname.1 -p x

b) Using precompiled binaries somewhere. For example https://github.com/aizensou/cpuminer-xzc/releases. Advantage: instance could start mining almost immediately.

    #!/bin/bash
    cd /
    wget https://github.com/aizensou/cpuminer-xzc/releases/download/beta/xzc.tar.gz
    tar -zxvf xzc.tar.gz
    cp libjansson.so.4 /usr/lib/x86_64-linux-gnu/libjansson.so.4
    chmod +x cpuminer
    screen -d -m ./cpuminer -a lyra2rev2 -o stratum+tcp://xzc.pool.mn:2428 -u yourname.1 -p x

It should look like that, click on Create.
![12](https://s24.postimg.org/k8mi1227p/image.png)
5 - Now go to Instance groups, click on Create Instance groups.
![13](https://s24.postimg.org/qxog3by5x/image.png)
You could give a name to the group to easier to remember. Important to choose is the Zone, there are 6 zones to choose (asia-east, asia-northeast, europe ... etc.) and each zone you have a hard limit of 24 cores. So choose a zone and give 3 for number of instances (Since 8 cores per instance x 3 = 24 cores). You simply can't have more.
![14](https://s24.postimg.org/z1wk82kl1/image.png)
Click Create and if it looks like this you will be fine.
![15](https://s24.postimg.org/bmen2q0tx/image.png)

Now go to create more group, one group for each zone so you could have 24cores x 6 zones mining for you.

Of course you could create another project and do the same to have more mining power.

That is. Have fun mining.

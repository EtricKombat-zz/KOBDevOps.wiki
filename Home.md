# I) Automated Step

## QuickStart - Automated Script for Ubuntu 18.04
please click on the picture 
<tr><th><a href="https://github.com/EtricKombat/KOBDevOps/blob/master/KOB_Modularized"><img src="https://github.com/EtricKombat/KOBDevOps/blob/master/docs/assets/processing-automation.gif" width="100"/></a></th></tr>

# II) Manuel Steps

## Ubuntu 18.04 LTS update / upgrade 
please click on the picture for playback

<table>
<tr><th>Ubuntu </th><th>Ubuntu Update playback</th></tr>
<tr><td><a href="https://www.youtube.com/watch?v=ONXfL6evR0Q?autoplay=1"><img src="https://github.com/EtricKombat/KOBDevOps/blob/master/docs/assets/Ubuntu_16.04_LTS_Starting.gif" width="300"/></a></td><td><a href="https://www.youtube.com/watch?v=QbmRXJJKsvs?autoplay=1"><img src="https://asciinema.org/a/Hp3WiQj6CzV4Rl99dal8HnmM7.png" width="300"/></a></td></tr>
</table>



<table>
<tr><th>Commands : </th></tr>
<tr><td>apt-get update -y</td></tr>
<tr><td>apt-get upgrade -y</td></tr>
</table>

<table>
<tr><th>If behind proxy server- add below listed proxy config to /etc/apt/apt.conf </th></tr>
<tr><td>Acquire::http::proxy "http://username:password@domain.name.com:port/";</td></tr>
<tr><td>Acquire::ftp::proxy "ftp://username:password@domain.name.com:port/";</td></tr>
<tr><td>Acquire::https::proxy "https://username:password@domain.name.com:port/";</td></tr>
<tr><td>Acquire::socks::proxy "socks://username:password@domain.name.com:port/";</td></tr>
<tr><th>Exporting Proxy Env variable</th></tr>
<tr><td>export http_proxy=http://username:password@domain.name.com:port/</td></tr>
<tr><td>export https_proxy=http://username:password@domain.name.com:port/</td></tr>
<tr><td>export ftp_proxy=ftp://username:password@domain.name.com:port/</td></tr>
<tr><td>export socks_proxy=socks://username:password@domain.name.com:port/</td></tr>
</table>


        
        
        



---



## Git Installation 
please click on the picture for playback

<table>
<tr><th>What is Git?</th><th>Git Installation playback</th></tr>
<tr><td><a href="https://www.youtube.com/watch?v=_Jmkvv_nKTE?autoplay=1"><img src="https://github.com/EtricKombat/KOBDevOps/blob/master/docs/assets/git.gif" width="300"/></a></td><td><a href="https://www.youtube.com/watch?v=ZMgLZUYd8Cw?autoplay=1"><img src="https://asciinema.org/a/BzDBQHxgTkSm5h4c57MDox62w.png" width="300"/></a></td></tr>
</table>


<table>
 <tr><th>Commands : </th></tr>
 <tr><td>apt install git -y</td></tr>
 <tr><td>git --version</td></tr>
 <tr><td>git config --global user.name "username"</td></tr>
 <tr><td>git config --global user.email "email"</td></tr>
</table>
<table>
 <tr><th>If behind proxy server- run the below listed config commands </th></tr>
 <tr><td>git config --global http.proxy http://username:password@domain.name.com:port</td></tr>
 <tr><td>git config --global https.proxy http://username:password@domain.name.com:port</td></tr>
 <tr><td>git config --global http.sslVerify false</td></tr>
 <tr><td>apt install ca-certificates</td></tr>
 <tr><td>git config --system http.sslcainfo /bin/curl-ca-bundle.crt</td></tr>
 </table>



---



## Python Installation
please click on the picture for playback

<table>
<tr><th>Python Language </th><th>Python Installation playback</th></tr>
<tr><td><a href="https://www.youtube.com/watch?v=Y8Tko2YC5hA?autoplay=1"><img src="https://github.com/EtricKombat/KOBDevOps/blob/master/docs/assets/Python2.gif" width="300"/></a>
</td><td><a href="https://www.youtube.com/watch?v=gFMvYBC7PEg?autoplay=1"><img src="https://asciinema.org/a/N53bNXwq0auE79NOSSKaOf8a5.png" width="300"/></a></td></tr>
</table>

<table>
 <tr><th>Commands : </th></tr>
 <tr><td>apt install software-properties-common -y</td></tr>
 <tr><td>sudo -E add-apt-repository ppa:ubuntu-toolchain-r/ppa</td><</tr>
<tr><td>apt install Python3.7 -y</td><</tr>
 </table>

---






## Docker Installation 
please click on the picture for playback

<table>
<tr><th>What is Docker? </th><th>Docker Installation playback</th></tr>
<tr><td><a href="https://www.youtube.com/watch?v=t9YuqwGYUUg?autoplay=1"><img src="https://github.com/EtricKombat/KOBDevOps/blob/master/docs/assets/docker.gif" width="300"/></a>
</td><td><a href="https://www.youtube.com/watch?v=W7BvS942UZA?autoplay=1"><img src="https://asciinema.org/a/n9GJZd2QQ4aKK0bqXD5Q0eiOc.png" width="300"/></a></td></tr>
</table>

<table>
 <tr><th>Docker - Commands : </th></tr>
 <tr><td>sudo apt-get remove docker docker-engine docker-ce docker-ce-cli docker.io</td><</tr>
 <tr><td>apt-get update -y</td><</tr>
<tr><td>apt install docker.io</td><</tr>
<tr><td>systemctl start docker</td><</tr>
<tr><td>systemctl enable docker</td><</tr>
 <tr><td>apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common -y</td><</tr>
 <tr><td>curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -</td><</tr>
 <tr><td>apt-key fingerprint 0EBFCD88</td><</tr>
 <tr><td>lsb_release -cs</td><</tr>
 <tr><td>add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu  $(lsb_release -cs) stable"</td><</tr>
 <tr><td>apt-get update -y</td><</tr>
<tr><td>apt-get install docker-ce docker-ce-cli containerd.io -y</td><</tr>
<tr><td>docker run hello-world</td><</tr>
<tr><th>Docker Compose - Commands : </th></tr>
<tr><td>curl -L "https://github.com/docker/compose/releases/download/1.24.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose</td><</tr>
<tr><td>chmod +x /usr/local/bin/docker-compose</td><</tr>
<tr><td>docker --version</td><</tr>
<tr><td>docker-compose --version</td><</tr>
<tr><td>docker login</td><</tr>
</table>

<table>
<tr><th>Docker behind proxy </th></tr>
<tr><td>mkdir -p /etc/systemd/system/docker.service.d/</td></tr>
<tr><td>touch /etc/systemd/system/docker.service.d/https-proxy.conf</td></tr>
<tr><td>echo -e "[Service]\nEnvironment="HTTPS_PROXY=http://username:password@domain.name.com:port"">>/etc/systemd/system/docker.service.d/https-proxy.conf </td></tr>
<tr><td>rm -rf /root/.docker/config.json</td><</tr>
<tr><td>docker login</td><</tr>
<tr><td>sed -i '$ d' /root/.docker/config.json</td><</tr>
<tr><td>echo -e ",\n "\""proxies"\"": {\n\t "\""default"\"": {\n\t\t "\""httpProxy"\"": "\""http://username:password@domain.name.com:port"\"",\n\t\t "\""httpsProxy"\"": "\""https://username:password@domain.name.com:port"\"",\n\t\t "\""noProxy"\"": "\""localhost,127.0.0.0/8,*.local,host.docker.internal"\"" \n\t\t}\n\t}\n}">>/root/.docker/config.json
</td><</tr>
</table>


 

	
        


---







## NPM Installation 
please click on the picture for playback

<table>
<tr><th>What is NPM ?</th><th>NPM Installation playback</th></tr>
<tr><td><a href="https://www.youtube.com/watch?v=ZNbFagCBlwo?autoplay=1"><img src="https://github.com/EtricKombat/KOBDevOps/blob/master/docs/assets/NPM.jpeg" width="300"/></a>
</td><td><a href="https://www.youtube.com/watch?v=3AEkoU6llqc?autoplay=1"><img src="https://asciinema.org/a/Hp3WiQj6CzV4Rl99dal8HnmM7.png" width="300"/></a></td></tr>
</table>


<table>
<tr><th>NPM - Commands : </th></tr>
<tr><td>npm config rm proxy</td></tr>
<tr><td>npm config rm proxy --global</td></tr>
<tr><td>npm config rm https-proxy</td></tr>
<tr><td>npm config rm https-proxy --global</td></tr>
<tr><td>npm config rm registry</td></tr>
<tr><td>npm cache clean</td></tr>
<tr><td>sudo apt-get remove nodejs nodejs-dev node-gyp libssl1.0-dev npm</td></tr>
<tr><td>sudo apt-get install nodejs nodejs-dev node-gyp libssl1.0-dev npm</td></tr>
<tr><td>npm config set registry http://registry.npmjs.org</td></tr>
</table>
<table>
<tr><th>NPM - Proxy Commands : </th></tr>
<tr><td>npm config set https-proxy http://${uname}:${pword}@${prox}:${port}--global</td></tr>
<tr><td>npm config set https-proxy http://${uname}:${pword}@${prox}:${port}</td></tr>
<tr><td>npm config set proxy http://${uname}:${pword}@${prox}:${port}--global</td></tr>
<tr><td>npm config set proxy http://${uname}:${pword}@${prox}:${port}</td></tr>
<tr><td>npm config set strict-ssl false</td></tr>
</table>

---






## VON network - Build 
please click on the picture for playback

<table>
<tr><th>VON Installation </th><th>VON Installation playback</th></tr>
<tr><td><a href="https://asciinema.org/a/Hp3WiQj6CzV4Rl99dal8HnmM7?autoplay=1"><img src="https://github.com/EtricKombat/KOBDevOps/blob/master/docs/assets/VON1.gif" width="300"/></a>
</td><td><a href="https://asciinema.org/a/Hp3WiQj6CzV4Rl99dal8HnmM7?autoplay=1"><img src="https://asciinema.org/a/Hp3WiQj6CzV4Rl99dal8HnmM7.png" width="300"/></a></td></tr>
</table>


<table>
<tr><th>VON Network Build - Commands : </th></tr>
<tr><td>apt-get -y install build-essential nghttp2 libnghttp2-dev libssl-dev</td></tr>
<tr><td>mkdir -p /home/KOB</td></tr>
<tr><td>cd /home/KOB</td></tr>
<tr><td>git clone https://github.com/hyperledgerkochi/von-network.git</td></tr>
<tr><td>/home/KOB/von-network/manage rm</td></tr>
<tr><td>/home/KOB/von-network/manage build</td></tr>
</table>

---




## KOB - Build 
<table>
<tr><th>KOB - Build </th><th>KOB - Build playback</th></tr>
<tr><td><a href="https://asciinema.org/a/Hp3WiQj6CzV4Rl99dal8HnmM7?autoplay=1"><img src="https://github.com/EtricKombat/KOBDevOps/blob/master/docs/assets/KOB-Logo-Dark.jpg.jpeg" width="300"/></a>

</td><td><a href="https://asciinema.org/a/Hp3WiQj6CzV4Rl99dal8HnmM7?autoplay=1"><img src="https://asciinema.org/a/Hp3WiQj6CzV4Rl99dal8HnmM7.png" width="300"/></a></td></tr>
</table>


please click on the picture for playback
<table>
<tr><th>KOB Build - Commands : </th></tr>
<tr><td>apt-get -y install build-essential nghttp2 libnghttp2-dev libssl-dev npm</td></tr>
<tr><td>mkdir -p /home/KOB</td></tr>
<tr><td>cd /home/KOB</td></tr>
<tr><td>git clone https://github.com/hyperledgerkochi/TheOrgBook.git</td></tr>
<tr><td>wget https://github.com/openshift/source-to-image/releases/download/v1.1.14/source-to-image-v1.1.14-874754de-linux-amd64.tar.gz</td></tr>
<tr><td>tar -xvzf source-to-image-v1.1.14-874754de-linux-amd64.tar.gz</td></tr>
<tr><td>mv s2i sti /usr/local/bin/</td></tr>
<tr><td>/home/KOB/TheOrgBook/docker/manage rm </td></tr>
<tr><td>/home/KOB/TheOrgBook/docker/manage build</td></tr>
</table>
---


# D-Flow -Build 
please click on the picture for playback

<table>
<tr><th>D-Flow -Build </th><th>D-Flow -Build playback</th></tr>
<tr><td><a href="https://asciinema.org/a/Hp3WiQj6CzV4Rl99dal8HnmM7?autoplay=1"><img src="https://github.com/EtricKombat/KOBDevOps/blob/master/docs/assets/SpringRole-Lead.gif" width="300"/></a>

</td><td><a href="https://asciinema.org/a/Hp3WiQj6CzV4Rl99dal8HnmM7?autoplay=1"><img src="https://asciinema.org/a/Hp3WiQj6CzV4Rl99dal8HnmM7.png" width="300"/></a></td></tr>
</table>
         


<table>
<tr><th>Green Light Build - Commands : </th></tr>
<tr><td>apt-get -y install build-essential nghttp2 libnghttp2-dev libssl-dev npm</td></tr>
<tr><td>mkdir -p /home/KOB</td></tr>
<tr><td>cd /home/KOB</td></tr>
<tr><td>git clone https://github.com/hyperledgerkochi/greenlight.git	</td></tr>
<tr><td>wget https://github.com/openshift/source-to-image/releases/download/v1.1.14/source-to-image-v1.1.14-874754de-linux-amd64.tar.gz</td></tr>
<tr><td>tar -xvzf source-to-image-v1.1.14-874754de-linux-amd64.tar.gz</td></tr>
<tr><td>mv s2i sti /usr/local/bin/</td></tr>
<tr><td>/home/KOB/greenlight/docker/manage rm </td></tr>
<tr><td>/home/KOB/greenlight/docker/manage build </td></tr>
</table>


---



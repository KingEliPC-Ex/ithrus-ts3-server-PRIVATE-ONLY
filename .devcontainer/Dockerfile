FROM ubuntu:22.04

RUN apt-get update && apt-get install -y wget bzip2 && \
    mkdir -p /opt/ts3server && \
    cd /opt/ts3server && \
    wget https://files.teamspeak-services.com/releases/server/3.13.7/teamspeak3-server_linux_amd64-3.13.7.tar.bz2 && \
    tar -xjf teamspeak3-server_linux_amd64-3.13.7.tar.bz2 --strip 1 && \
    rm teamspeak3-server_linux_amd64-3.13.7.tar.bz2

WORKDIR /opt/ts3server

EXPOSE 10011/tcp
EXPOSE 30033/tcp

CMD echo '=== ITHRUS TS3 SERVER STARTING ===' && ./ts3server_minimal_runscript.sh
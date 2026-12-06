FROM    127.0.0.1:5000/homed-service:latest
ADD     share /usr/share/homed-cloud-server
RUN     apt update
RUN     apt install -y curl rrdtool
RUN     mkdir /etc/homed
RUN     ln -s /data/homed-cloud-server.conf /etc/homed/homed-cloud-server.conf
COPY    homed-cloud-server /usr/bin/homed-cloud-server
ENV     QT_PLUGIN_PATH=/usr/lib/qt5/plugins
CMD     ["/usr/bin/homed-cloud-server"]

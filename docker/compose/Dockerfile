FROM jenkins/jenkins:lts

USER root
RUN apt-get update && apt-get install -y libatomic1 || \
    (curl -L -o /tmp/libatomic1.deb "https://mirrors.aliyun.com/debian/pool/main/g/gcc-14/libatomic1_14.2.0-19_arm64.deb" && \
     dpkg-deb -x /tmp/libatomic1.deb /tmp/libatomic_extract && \
     cp /tmp/libatomic_extract/usr/lib/aarch64-linux-gnu/libatomic.so.1.2.0 /usr/lib/aarch64-linux-gnu/ && \
     cd /usr/lib/aarch64-linux-gnu && ln -sf libatomic.so.1.2.0 libatomic.so.1 && \
     ldconfig && rm -rf /tmp/libatomic1.deb /tmp/libatomic_extract)
USER jenkins

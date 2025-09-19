FROM ubuntu:22.04

RUN apt-get update && apt-get install -y \
    openssh-server \
    sudo \
    python3 \
    && apt-get clean

# Create user-password and adding into sudo
RUN useradd -m -s /bin/bash user && echo "user:ubuntu" | chpasswd && adduser user sudo

# Configure SSH
RUN mkdir /var/run/sshd
RUN echo 'PermitRootLogin no' >> /etc/ssh/sshd_config
RUN echo 'PasswordAuthentication yes' >> /etc/ssh/sshd_config

# Expose SSH port
EXPOSE 22

# Run SSH daemon but don't daemonize
CMD [ "/usr/sbin/sshd","-D" ]
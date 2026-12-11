---
title: "Docker: Compromising a Privileged Container"
weight: 3
summary: "Break out of a privileged container by mounting the host's disk, then switch sides and find the evidence in the container and on the host."
format: "Red and blue walkthrough"
---

## Red: escape the privileged container

### Create the docker container and exec into it

```text
docker run -d --name comp -p 8090:80 \
  -v /home/khoi/site:/usr/share/nginx/html:rw \
  --privileged \
  nginx:1.27
```

![screenshot](images/image1.png)

### Identify mounts and permissions, and validate you are in a container

![screenshot](images/image8.png)

Docker ENV file is created by default in the root directory of the container.

![screenshot](images/image11.png)

Appears the host has mounted /dev/mapper/rhel-root which informs us the root device may be a RHEL device.

![screenshot](images/image6.png)

Pay close attention to the major and minor node versions of 253:0 related to the backing disk drive device. We will use this entry along with the privileged nature of this container to write to the host.

![screenshot](images/image4.png)

### Check your capabilities

Identify your permissions on the box (install cap tools).

![screenshot](images/image18.png)

Can see cap_sys_admin which is essentially admin.

![screenshot](images/image14.png)

### Write to the host

Using our new powers, we need to essentially create a binding from the container, to the host node via the physical storage medium.

![screenshot](images/image3.png)

As we can see, after we created a connection on disk to our container, we can write to the host machine.

## Blue: IOCs in the container

### Bash history

![screenshot](images/image5.png)

If you can catch a TA while they have hands on keyboard and have not started cleaning up, this can paint the entire picture of their activity.

### Anomalous mounts

![screenshot](images/image12.png)

Based on the available mounts, we may be able to see if the threat actor mounted to the host, or if an overscoped mount existed on the device.

![screenshot](images/image17.png)

![screenshot](images/image9.png)

Depending on distro your system may use a different package manager. In this case my container was running on an ubuntu image thus using apt.

## Blue: IOCs on the host

Upper Dir directory (where it writes to host).

![screenshot](images/image13.png)

![screenshot](images/image2.png)

![screenshot](images/image16.png)

![screenshot](images/image7.png)

![screenshot](images/image19.png)

## Blue: container enumeration from the host

![screenshot](images/image15.png)

Find container information with privileges and many other details.

![screenshot](images/image10.png)

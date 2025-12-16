# Task

## No 1

```bash 
sudo adduser koda
sudo adduser dako

cat /etc/passwd
koda:x:1004:1004:,,,:/home/koda:/bin/bash
dako:x:1005:1005:,,,:/home/dako:/bin/bash

sudo groupadd devteam

cat /etc/group | grep devteam
devteam:x:1006:

mkdir srv
cd srv
sudo mkdir projectX

/srv/projectX
```

## No 2

```bash 
/srv$ sudo chown koda:devteam projectX

drwxr-xr-x  2 koda devteam 4096 Dec 16 16:34 projectX/
```

## No 3
```bash 
sudo chmod 750 projectX/

drwxr-x---  2 koda devteam 4096 Dec 16 16:34 projectX/
```

## No 4

```bash 
su koda

cd projectX
koda@Laptop-Rahman:/srv/projectX$ touch Readme.md
koda@Laptop-Rahman:/srv/projectX$ mkdir src
koda@Laptop-Rahman:/srv/projectX$ mkdir data
koda@Laptop-Rahman:/srv/projectX$ cd src
koda@Laptop-Rahman:/srv/projectX/src$ touch app.sh
koda@Laptop-Rahman:/srv/projectX/src$ cd ..
koda@Laptop-Rahman:/srv/projectX$ cd data
koda@Laptop-Rahman:/srv/projectX/data$ touch input.txt
```

## No 5

```bash 
chmod u+x,g+x app.sh

-rwxrwx--- 1 koda devteam    0 Dec 16 16:56 app.sh*
```

## No 6

```bash 
chmod 600 input.txt
-rw------- 1 koda koda       0 Dec 16 16:56 input.txt
```

## No 7

```bash 
chmod -R 770 src/
drwxrwx--- 2 koda devteam 4096 Dec 16 16:56 src/
```

## No 8

```bash 
:/$ chown -R koda:devteam srv
```

## No 9

```bash 
chmod -R 770 projectX
drwxrwx---  4 koda devteam 4096 Dec 16 16:55 projectX/
```

## No 10

```bash 
chmod 764 Readme.md
-rwxrw-r-- 1 koda devteam    0 Dec 16 16:55 Readme.md*
```

## No 11

```bash 
sudo chown -R dako:devteam srv/

drwxrwxr-x   4 dako devteam    4096 Dec 16 16:55 srv/
```
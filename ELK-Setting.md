# docker 설치
```
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo usermod -aG docker $USER
```

# direct-lvm

프로덕션 환경에서는 loop-lvm 보다 direct-lvm 을 사용하는게 성능상 유리

```
sudo apt-get install lvm2 device-mapper-persistent-data
sudo systemctl stop docker

# edit /etc/docker/daemon.json
{
  "storage-driver": "devicemapper"
}

sudo systemctl start docker

# Storage Driver: devicemapper 확인 (Data file: /dev/loop0, Metadata file: /dev/loop1 => 현재 loop-lvm 인 상태)
docker info

# edit /etc/docker/daemon.json
{
  "storage-driver": "devicemapper",
  "storage-opts": [
    "dm.directlvm_device=/dev/xdf",
    "dm.thinp_percent=95",
    "dm.thinp_metapercent=1",
    "dm.thinp_autoextend_threshold=80",
    "dm.thinp_autoextend_percent=20",
    "dm.directlvm_device_force=false"
  ]
}

sudo systemctl restart docker


# Data file, Metadata file 비어있는지 확인
docker info
```

# start elk stack

```
git clone ~~

make
```
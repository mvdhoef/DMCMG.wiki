Welcome to the DMCMG wiki!

    docker run --name MinecraftMap -p 25555:80 -v /docker/minecraft/map:/usr/share/nginx/html:ro -d nginx
    docker run --name MinecraftMapGenerator -v /docker/minecraft/data/world:/mcserver -v /docker/minecraft/map:/map mvdhoef/dmcmg
    #textures    
    VERSION=1.8
    wget https://s3.amazonaws.com/Minecraft.Download/versions/${VERSION}/${VERSION}.jar
sudo docker run -v /docker/minecraft/data:/mcserver -v /docker/minecraft/map:/map -it --entrypoint=/bin/bash mcmap
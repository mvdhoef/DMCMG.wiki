Welcome to the DMCMG wiki!

    docker run --name MinecraftMap -p 25555:80 -v /docker/minecraft/map:/usr/share/nginx/html:ro -d nginx
    docker run --name MinecraftMapGenerator -v /docker/minecraft/data/world:/mcserver -v /docker/minecraft/map:/map mvdhoef/dmcmg
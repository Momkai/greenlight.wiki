# Deployment mechanisme

* Login als root op de BBB server
* ``cd greenlight``
* Maak de gewenste aanpassingen
* ``cd ~/greenlight``
* ``./scripts/image_build.sh knvbgreenlight release-v2``
* ``docker-compose down``
* ``docker-compose up -d``

#### Herstarten Greenlight
* Login als root op de BBB server
* ``cd ~/greenlight``
* ``docker-compose down``
* ``docker-compose up -d``

#### Meekijken met de applicatie (deployment)
* Login als root op de BBB server
* ``docker logs -f greenlight-v2``

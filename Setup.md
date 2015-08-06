This is the tile server used by the [Explorer](https://github.com/WingLongitude/tile-server to render all the points is [Windshaft](https://github.com/CartoDB/Windshaft).

## Mapnik

On Ubuntu platform:
```bash
sudo add-apt-repository ppa:mapnik/v2.2.0
sudo apt-get update
sudo apt-get install libmapnik-dev
```

For other platforms, see Installation from Mapnik : https://github.com/mapnik/mapnik/wiki/Mapnik-Installation

## Node.js
Tested with node.js version 0.10+

## Required tools
```
sudo apt-get install git build-essential
```

## Redis
Windshaft uses Redis to keep tiles styling
```bash
sudo apt-get install redis-server
```

## Tile Server
Required packages:
```bash
sudo apt-get install pkg-config libcairo2-dev libjpeg8-dev libgif-dev
```
* Clone this project [tile-server](https://github.com/WingLongitude/tile-server)
* Inside the 'tile-server' folder, do:
```bash
npm install
```
* Edit the file `config.json` to set proper access your database.
* Start the application: 
```bash
node tile-server.js
```

Note: if you are running in production mode, a simple way to keep the process running after connection to the server is terminated is by using nohup to start the service:
```bash
nohup node tile-server.js
```
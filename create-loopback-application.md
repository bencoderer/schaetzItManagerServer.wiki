<https://docs.strongloop.com/display/APIS/Creating+a+new+API>

1. `$ cd ~`
2. `$ mkdir apps`
3. `$ slc loopback`
4. `$ cd schaetzitsvr`

<https://docs.strongloop.com/display/public/LB/Connect+your+API+to+a+data+source>

5. `$ npm install loopback-connector-mongodb --save`
5. `$ npm install loopback-connector-mysql --save`
6. `$ slc loopback:datasource`
    mongodbsvr
    localhost
    schaetzit
7. `$ slc loopback:model`
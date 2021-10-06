## # services/ami.js
```'use strict'

const libami       = require('asterisk-manager-tls');
const ami = libami();

module.exports = ami;
```


## #repositories/ami.js
```'use strict'

let ee        = require('../services').EventEmitter;
let ami       = require('../services').ami;


ami.on('close', function(){
    ee.emit('ami|closeed');	
});

ami.on('error', function(e){
    console.log('LOGe',e);	
});

ami.on('EventAny', (data)=>{
    console.log('LOG',data);
});

ami.on('connect',()=>{    

    console.log('AMI connected socket');
    
});

ami.on('Ready', function(){    
    console.log('AMI started');	
    loadAMI = 1;
});

ee.on('ami|start',function(){
    if(     loadAMI == 1 ){
	console.log('AMI just started');
	return;
    }
    const options = {
	'hostname' : 'hostname',    
	'port'     : 'port',
	'username' : 'user',
	'password' : 'password',
	'ssl'      : 'off'
    };
    
    ami.login(options);

});

ee.on('ami|disconnect', function(){
    ami.disconnect();
    loadAMI=0;
    console.log('AMI disconnect');
});

ee.on('ami|start|force',function(){
    console.log('AMI force null');
    loadAMI=0;
    ee.emit('ami|start');
});

ee.on('ami|restart',function(){
    ee.emit('ami|close');
    ee.emit('ami|start');
});

ee.on('ami|close',function(){
    ami.logoff();
    console.log('AMI Close');
    loadAMI=0;
});
`